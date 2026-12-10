# TP — Proxmox VE sur AWS EC2
 
## Objectifs

- Installer **Proxmox VE** sur une instance EC2 avec virtualisation imbriquée et l'administrer via son **interface web** ;
- Configurer un réseau **NAT** et un réseau **privé** pour les invités ;
- Créer une **machine virtuelle**  et des **conteneurs** (LXC) ;
- **Comparer** une VM et un conteneur.

## Architecture

```
AWS (Nitro, L0)
 └── EC2 r8i.large : Debian 13 + Proxmox VE (L1)
      ├── vnetnat  10.10.10.0/24    (NAT + DHCP → Internet)
      ├── vmbr1    192.168.100.0/24 (réseau privé)
      └── Invités (L2) : VM Alpine, conteneur Debian
```

> Sur EC2, on ne peut pas démarrer sur une ISO : on installe Proxmox VE **par-dessus Debian 13**, ce qui est une méthode d'installation officielle.

---
## Partie 1 — Installation de Proxmox VE

### 1.1. Lancement de l'instance

| Paramètre | Valeur |
|---|---|
| Nom | `pve-lab` |
| AMI | **Quick Start → Debian → Debian 13 (HVM), SSD Volume Type**, architecture **64-bit (x86)** |
| Type | `r8i.large` |
| Paire de clés | Créez une paire de clés `mykey` (format `.pem`) |
| Stockage | 40 Gio gp3 |
| Détails avancés → **Virtualisation imbriquée** | **Activer** |
| Groupe de sécurité | SSH (22) et **TCP 8006** depuis **0.0.0.0/0** |

### 1.2. Connexion et vérification de la virtualisation imbriquée

Connectez-vous au serveur, puis passez en root :

```bash
ssh -i mykey.pem admin@<IP_PUBLIQUE>
sudo -i
```

> **Toutes les commandes de la Partie 1 s'exécutent en root.** Après chaque connexion SSH (y compris après un `reboot`), exécutez `sudo -i` : l'invite doit se terminer par `#`.

Vérifiez que le processeur expose bien la virtualisation matérielle :

```bash
grep -cE 'vmx|svm' /proc/cpuinfo     # doit afficher un nombre > 0
```

### 1.3. Nom du serveur

- Empêchez cloud-init (l'outil qui configure l'instance au démarrage) de remettre le nom d'hôte AWS et de réécrire `/etc/hosts` à chaque redémarrage :

```bash
printf 'preserve_hostname: true\nmanage_etc_hosts: false\n' > /etc/cloud/cloud.cfg.d/99-proxmox.cfg
```

- Renommez le serveur `pve` :

```bash
hostnamectl set-hostname pve
```

- Faites correspondre ce nom à l'adresse privée du serveur (Proxmox exige que son nom pointe vers une adresse réelle, pas vers `127.0.0.1`) :

```bash
IP_PRIV=$(hostname -I | awk '{print $1}')
printf "127.0.0.1 localhost\n${IP_PRIV} pve.lab.local pve\n" > /etc/hosts
hostname --ip-address        # doit afficher l'adresse privée (172.31.x.x)
```

### 1.4. Préconfiguration de l'installation

- Repérez le disque principal du serveur (en général `nvme0n1`) :

```bash
lsblk
```

- Indiquez à l'avance les réponses aux questions posées pendant l'installation (disque de démarrage GRUB et configuration du mail) pour éviter les écrans interactifs :

```bash
echo "grub-pc grub-pc/install_devices multiselect /dev/nvme0n1" | debconf-set-selections
echo "postfix postfix/main_mailer_type select Local only" | debconf-set-selections
echo "postfix postfix/mailname string pve.lab.local" | debconf-set-selections
```

### 1.5. Ajout du dépôt Proxmox VE

- Indiquez à `apt` où télécharger les paquets Proxmox :

```bash
cat > /etc/apt/sources.list.d/pve-install-repo.sources << 'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
```

- Téléchargez la clé qui garantit l'authenticité des paquets :

```bash
wget https://enterprise.proxmox.com/debian/proxmox-archive-keyring-trixie.gpg -O /usr/share/keyrings/proxmox-archive-keyring.gpg
```

### 1.6. Mise à jour du système

- Mettez à jour Debian en mode non interactif, en conservant les fichiers de configuration existants :

```bash
export DEBIAN_FRONTEND=noninteractive
APT_OPTS='-y -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold'
apt update && apt full-upgrade $APT_OPTS
```

### 1.7. Installation du noyau Proxmox

- Installez le noyau Linux fourni par Proxmox, puis redémarrez dessus :

```bash
apt install $APT_OPTS proxmox-default-kernel
ls /boot | grep pve          # un noyau -pve doit être présent
reboot
```

### 1.8. Installation de Proxmox VE

- Reconnectez-vous, passez en root et vérifiez le noyau :

```bash
ssh -i mykey.pem admin@<IP_PUBLIQUE>
sudo -i
uname -r                     # doit se terminer par -pve
```

- Installez les paquets de Proxmox VE (les variables sont redéfinies car elles sont perdues au redémarrage) :

```bash
export DEBIAN_FRONTEND=noninteractive
APT_OPTS='-y -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold'
apt install $APT_OPTS proxmox-ve postfix open-iscsi chrony
```

### 1.9. Suppression du noyau Debian

- Listez les noyaux installés :

```bash
dpkg -l 'linux-image*' | grep ^ii
```

- Supprimez le noyau Debian pour que le serveur démarre forcément sur le noyau Proxmox :

```bash
apt remove -y linux-image-amd64 linux-image-cloud-amd64 'linux-image-6.12*' os-prober
update-grub
```

### 1.10. Préparation du réseau

- Permettez au système de lire la configuration réseau que Proxmox générera dans la Partie 2 :

```bash
echo 'source /etc/network/interfaces.d/*' >> /etc/network/interfaces
tail -1 /etc/network/interfaces   # doit afficher la ligne ajoutée
```

> Ne modifiez pas la configuration de la carte réseau principale (`enp39s0`, visible avec `ip -br a`) : elle reste gérée par cloud-init.

### 1.11. Mot de passe root et redémarrage

- Définissez le mot de passe qui servira à se connecter à l'interface web, puis redémarrez :

```bash
passwd root
reboot
```

### 1.12. Accès à l'interface web

- Ouvrez `https://<IP_PUBLIQUE>:8006`, acceptez l'avertissement de certificat (auto-signé), puis connectez-vous :

     - **User name :** `root`
     - **Realm :** Linux PAM standard authentication
    - **Password :** celui défini à l'étape 1.11
    - **Language :** English

- Dans **Datacenter → Storage → local → Edit**, vérifiez que le champ **Content** inclut **Disk image** et **Container**.

<img src="images/home.png" width="100%">

> L'IP publique change à chaque nouvelle session AWS Academy : vérifiez-la dans la console EC2.

---
## Partie 2 — Préparer le réseau des machines virtuelles 


Une machine virtuelle, comme un vrai ordinateur, a besoin d'être **branchée sur un réseau** pour obtenir une adresse IP et accéder à Internet. Avant de créer nos VM, nous devons donc leur préparer ce réseau à l'intérieur du serveur Proxmox.

Le  serveur Proxmox est loué chez Amazon et ne dispose que d'**une seule adresse** reconnue par le réseau d'Amazon. Les VMs ne peuvent pas obtenir leurs propres adresses sur ce réseau : leurs messages seraient bloqués. Le serveur Proxmox va donc jouer pour elles le rôle d'une **box Internet** :
- il crée un **réseau interne** sur lequel on branche les VM ;
- il **distribue automatiquement** une adresse IP à chaque VM (**DHCP**), ainsi que l'adresse d'un **serveur DNS**, qui traduit les noms (comme `alpinelinux.org`) en adresses IP ;
- il sert de **porte de sortie** vers Internet (**passerelle**) ;
- il fait sortir les VM avec **sa propre adresse** (**NAT**), comme une box le fait pour les appareils d'une maison.

<img src="images/reseau-vnetnat-nb.png" width="70%">


- Proxmox construit ce réseau avec son module **SDN** (*Software-Defined Networking*, réseau défini par logiciel), en trois éléments imbriqués :

| Élément | Nom dans le TP | Rôle |
|---|---|---|
| **Zone** | `natzone` | Le type de réseau. Une zone *Simple* est un réseau local à notre serveur. |
| **VNet** | `vnetnat` | Le switch virtuel sur lequel on branchera les VM. |
| **Sous-réseau** | `10.10.10.0/24` | La plage d'adresses du réseau, la passerelle, le NAT et le DHCP. |

### 2.1. Prérequis

Dans **pve → Shell** :

- Vérifier que le système lit bien la configuration réseau générée par Proxmox :

```bash
tail -1 /etc/network/interfaces        # doit afficher : source /etc/network/interfaces.d/*
```

  Si cette ligne n'apparaît pas, ajoutez-la :

```bash
echo 'source /etc/network/interfaces.d/*' >> /etc/network/interfaces
```

- Installer le serveur DHCP utilisé par Proxmox pour distribuer les adresses aux VM. Proxmox lance sa propre copie de dnsmasq pour notre réseau : on désactive celle de Debian pour éviter un conflit.

```bash
apt install -y dnsmasq && systemctl disable --now dnsmasq
```

- Autoriser le serveur à faire passer les messages entre le réseau des VM et Internet (routage) :

```bash
echo 'net.ipv4.ip_forward=1' > /etc/sysctl.d/99-nat.conf && sysctl --system
```

### 2.2. Création du réseau

Dans **Datacenter → SDN** (faites défiler le menu de gauche si besoin) :

1. **Zones → Add → Simple**
   - ID : `natzone`
   - Cochez **Advanced** en bas de la fenêtre, puis cochez **Automatic DHCP **
   
<img src="images/natzone0.png" width="70%">

<img src="images/natzone1.png" width="70%">

2. **VNets → Create**
   - Name : `vnetnat`
   - Zone : `natzone`

<img src="images/natzone2.png" width="70%">

3. Sélectionnez `vnetnat`, puis **Subnet → Create**
   - Subnet : `10.10.10.0/24`
   - Gateway : `10.10.10.1`
   - Cochez **SNAT** (c'est le NAT : les VM sortent avec l'adresse du serveur)
   - **DHCP DNS Resolver** : `8.8.8.8` (serveur DNS transmis aux VM). Laissez **DNS Zone Prefix** vide.
   - Onglet **DHCP Ranges** : de `10.10.10.100` à `10.10.10.200`


<img src="images/subnet1.png" width="50%">

<img src="images/subnet2.png" width="50%">

4. Revenez sur **SDN** et cliquez sur **Apply** : la zone `natzone` doit passer à l'état **ok** (rafraîchissez la page si besoin).

<img src="images/sdn1.png" width="85%">

### 2.3. Vérification

Dans **pve → Shell** :

```bash
ip -br a | grep vnetnat            # le switch virtuel avec l'adresse 10.10.10.1
iptables -t nat -L POSTROUTING -n           # la règle de NAT créée par Proxmox
```

- **NAT (SNAT)** : quand un paquet envoyé par une VM (`10.10.10.x`) sort du serveur, son adresse d'expéditeur est remplacée par celle du serveur (`172.31.x.x`, réseau par défaut de AWS), la seule connue du réseau d'Amazon.
- **Suivi des connexions** : le serveur mémorise chaque traduction. Quand la réponse revient, il sait à quelle VM la renvoyer.
- **Routage** : le serveur fait passer les paquets entre le réseau des VM (`vnetnat`) et sa carte réseau (`enp39s0`), grâce à l'option `ip_forward` activée en prérequis.

---
## Partie 3 — Création des machines virtuelles

1. Sur <https://alpinelinux.org/downloads/>, copiez le lien de l'ISO **Virtual — x86_64** (version standard) ;
2. **pve → local → ISO Images  → Download from URL**, collez le lien, **Interroger l'URL**, puis **Télécharger** ;

<img src="images/image.png" width="85%">

3. **Créer VM** :

| Paramètre | Valeur                 |
| --------- | ---------------------- |
| ID / Nom  | `100` / `vm1`          |
| OS        | Alpine Virtual         |
| Disks     | 3 Go, stockage `local` |
| CPU       | 1 cœur                 |
| Memory    | 512 Mo                 |
| Network   | Pont **`vnetnat`**     |
<img src="images/vm1.png" width="85%">

4. Démarrez la VM, ouvrez la **Console**, connectez-vous en `root` (sans mot de passe) et lancez l'installation (Tapez  `setup-alpine`):

<img src="images/vm2.png" width="95%">

```
setup-alpine
  clavier : fr / fr-azerty     hostname : vm1
  eth0 : dhcp                  mot de passe root : ********
  fuseau : Africa/Tunis        miroir : f
  SSH : openssh                disque : sda → sys → y
```

5. Retirez l'ISO (**Hardware → CD/DVD Drive→ Edit → Do not use any media**)

<img src="images/vm4.png" width="95%">

6. Redémarrez la VM, puis vérifiez :

```sh
ip a                         # adresse entre 10.10.10.100 et 10.10.10.200
ping -c 3 alpinelinux.org    # accès à Internet par nom
```

7. Arrêtez `vm1`, clic droit → **Clone** : `vm2` (ID `101`, mode **Full clone (clone complet)**). Démarrez les deux VM, puis faites un `ping` de `vm1` vers `vm2`.

---
## Partie 4 — Réseau privé 

1. **pve → System → Network → Create → Linux Bridge** :
   - Name : `vmbr1`
   - IPv4/CIDR : `192.168.100.1/24`
   - **Bridge ports : laisser vide**

   Cliquez sur **Apply Configuration**.

2. Pour `vm1` et `vm2` : **Hardware → Add → Network Device**, Bridge `vmbr1`.

3. Dans chaque VM, ajoutez la configuration de la seconde carte réseau (`eth1`) à la fin du fichier `/etc/network/interfaces`, avec l'éditeur **vi**.

#### Utiliser vi en bref

vi a **deux modes** :
- le **mode commande** (à l'ouverture) : les touches servent à se déplacer et à donner des ordres ;
- le **mode insertion** : ce que vous tapez s'écrit dans le fichier.

| Touche | Action |
|---|---|
| **G** | aller à la dernière ligne du fichier |
| **o** | ouvrir une nouvelle ligne sous le curseur et passer en insertion |
| **Échap** | revenir au mode commande |
| `:wq` puis **Entrée** | enregistrer et quitter |
| `:q!` puis **Entrée** | quitter **sans** enregistrer (en cas d'erreur) |

> En cas de doute sur le mode, appuyez sur **Échap** : vous revenez toujours au mode commande.

#### Modifier le fichier

```sh
vi /etc/network/interfaces
```

1. Appuyez sur **G** pour aller à la fin du fichier ;
2. Appuyez sur **o** pour ouvrir une nouvelle ligne ;
3. Tapez les lignes suivantes :

```
auto eth1
iface eth1 inet static
    address 192.168.100.11/24
```

> Dans `vm2`, utilisez l'adresse `192.168.100.12/24`.

4. Appuyez sur **Échap**, puis tapez `:wq` et **Entrée**.

Vérifiez le contenu du fichier :

```sh
cat /etc/network/interfaces
```

4. Appliquez la configuration et testez :

```sh
rc-service networking restart
ip a                              # eth1 doit avoir l'adresse 192.168.100.11
ping -c 3 192.168.100.12          # depuis vm1, vers vm2
```

> **Question 1.** Quelle est la différence entre `vnetnat` et `vmbr1` ? Les VM peuvent-elles accéder à Internet par `vmbr1` ? Pourquoi ?

---
## Partie 5 — Conteneurs 

1. **pve → local (pve) → CT Templates → Templates** : sélectionnez **debian-13-standard**, puis **Download** ;
2. Cliquez sur **Create CT** (en haut à droite) :

| Onglet | Paramètre | Valeur |
|---|---|---|
| General | CT ID / Hostname | `200` / `ct-web` |
| General | Password | à votre choix |
| Template | Template | debian-13-standard |
| Disks | Disk size (GiB) | `2` |
| CPU | Cores | `1` |
| Memory | Memory / Swap (MiB) | `512` / `512` |
| Network | Bridge / IPv4 | **`vnetnat`** / **DHCP** |

3. Sélectionnez `ct-web`, cliquez sur **Start**, puis ouvrez la **Console** (`root`) :

```bash
ip a                              # notez l'adresse IP du conteneur
apt update && apt install -y apache2
```

4. Rendez Apache accessible depuis votre navigateur.

Le conteneur se trouve sur le réseau interne `vnetnat` : il n'est pas joignable directement depuis l'extérieur. On crée donc sur le serveur Proxmox une **redirection de port** (**DNAT**) : tout ce qui arrive sur le **port 8080** du serveur est renvoyé vers le **port 80** (le port web) du conteneur.

> Ces commandes s'exécutent **sur le nœud Proxmox** (**pve → Shell**), en root : l'invite doit être `root@pve:~#`.

- Vérifiez d'abord que le serveur joint bien Apache dans le conteneur (remplacez `<IP_ct-web>` par l'adresse notée à l'étape 3, **sans masque**, par exemple `10.10.10.102`) :

```bash
curl -s http://<IP_ct-web> | head -5      # doit afficher le début de la page Apache
```

- Créez la règle de redirection  :

```bash
IFACE=$(ip route show default | awk '{print $5}')    # interface principale (ex. enp39s0)
iptables -t nat -A PREROUTING -i $IFACE -p tcp --dport 8080 \
         -j DNAT --to-destination <IP_ct-web>:80
```

- Vérifiez que la règle est en place :

```bash
iptables -t nat -L PREROUTING -n --line-numbers
```

```
num  target  prot opt source      destination
1    DNAT    tcp  --  0.0.0.0/0   0.0.0.0/0    tcp dpt:8080 to:10.10.10.102:80
```

- **DNAT** (*Destination NAT*) : quand un paquet arrive sur le serveur (`PREROUTING`, c'est-à-dire **dès son arrivée**, avant que le serveur décide où l'envoyer) sur le port `8080`, son **adresse de destination** est remplacée par celle du conteneur (`10.10.10.102:80`). Le serveur le transmet ensuite au conteneur par le réseau `vnetnat`.
- **Suivi des connexions** : comme pour le SNAT, le serveur mémorise la traduction. La réponse d'Apache repart vers le navigateur avec l'adresse du serveur.

> En cas d'erreur, supprimez une règle par son numéro : `iptables -t nat -D PREROUTING 1`.
>
> Cette règle n'est pas conservée au redémarrage du serveur : il faudra la recréer si besoin.

5. Ajoutez au groupe de sécurité une règle **TCP 8080 depuis 0.0.0.0/0**, puis ouvrez `http://<IP_PUBLIQUE>:8080`.

<img src="images/apache.png" width="70%">

> **Question 2.** Décrivez le chemin d'une requête HTTP depuis votre navigateur jusqu'au serveur Apache du conteneur.

#### À retenir : SNAT et DNAT

Les deux mécanismes modifient une adresse des paquets qui traversent le serveur Proxmox, mais dans des sens opposés :

- **SNAT** (Partie 2) : pour le trafic qui **sort** des VM vers Internet. On remplace l'adresse de l'**expéditeur** (la VM) par celle du serveur. Il permet aux VM d'**accéder** à Internet.
- **DNAT** (Partie 5) : pour le trafic qui **entre** depuis Internet vers une VM ou un conteneur. On remplace l'adresse du **destinataire** (le serveur) par celle du conteneur. Il permet de **rendre un service accessible** depuis l'extérieur.

## Partie 6 — VM ou conteneur ? 

Complétez le tableau :

| | `vm1` | `ct-web` |
|---|---|---|
| Temps de démarrage | | |
| `uname -r` dans l'invité | | |
| Mémoire utilisée (onglet **Résumé**) | | |

Dans le Shell du nœud :

```bash
uname -r
ps aux | grep apache2
```

> **Question 3.** Comparez les noyaux affichés. Pourquoi les processus Apache du conteneur sont-ils visibles depuis le nœud ?
>
> **Question 4.** Quels mécanismes du noyau Linux isolent un conteneur LXC ?
>
> **Question 5.** Donnez un cas d'usage adapté à une VM et un cas d'usage adapté à un conteneur.

---
 
