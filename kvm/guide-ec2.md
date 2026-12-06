# Préparer une VM EC2 avec virtualisation imbriquée (Nested Virtualization)

Ce guide décrit comment créer, sur AWS EC2, une instance Ubuntu capable d'exécuter elle-même des machines virtuelles (KVM). Cette instance servira d'hôte pour le TP.

> **Prérequis** : un compte AWS (Academy ou personnel), un client SSH (Terminal Windows, PowerShell, Linux ou macOS).

---

## Étape 1 : Ouvrir la console EC2

- Dans la barre de recherche de la console AWS, tapez `ec2` puis cliquez sur **EC2 – Virtual Servers in the Cloud**.

![Recherche EC2](images/01-recherche-ec2.png)

- Vérifiez la région (ici **US East – N. Virginia**), puis cliquez sur **Launch instance**.

![Dashboard EC2](images/02-dashboard-ec2.png)

## Étape 2 : Nommer l'instance et choisir l'AMI

- **Name** : `VM-KVM`
- **AMI** : **Ubuntu Server 26.04 LTS (HVM)**, architecture **64-bit (x86)**

![Nom et AMI](images/03-nom-ami.png)

## Étape 3 : Choisir le type d'instance

- Dans **Instance type**, cherchez `r8i` et sélectionnez **r8i.large** (2 vCPU, 16 GiB).

>  Les instances *Free tier* (`t3.micro`…) ne supportent pas la virtualisation imbriquée. Il faut une famille récente compatible, comme `r8i`.

![Type d'instance](images/04-type-instance.png)

## Étape 4 : Créer une paire de clés

- Cliquez sur **Create new key pair** :

- **Nom** : `labkey`
- **Type** : RSA
- **Format** : `.pem` (OpenSSH)

Le fichier `labkey.pem` est téléchargé automatiquement. **Conservez-le** : il ne pourra pas être téléchargé une seconde fois.

![Key pair](images/05-key-pair.png)

## Étape 5 : Configurer le stockage

- Mettez le volume racine à **30 GiB**, en **gp3**. Il faut de la place pour les images disque des VM invitées.

![Stockage](images/06-stockage.png)

- Laissez le reste par défaut (le security group autorise SSH sur le port 22), puis cliquez sur **Launch instance**.

![Lancement réussi](images/07-lancement-ok.png)

## Étape 6 : Arrêter l'instance

La virtualisation imbriquée ne peut être activée que sur une instance **arrêtée**.
- Sélectionnez l'instance, puis **Instance state → Stop instance**.

![Arrêt](images/08-arret-instance.png)

## Étape 7 : Activer la virtualisation imbriquée

- Une fois l'instance à l'état **Stopped** : **Actions → Instance settings → Change CPU options**.

![Change CPU options](images/09-actions-cpu-options.png)

- Cochez **Specify CPU options** (2 threads × 1 cœur = 2 vCPU).
- **Nested virtualization** : **Enable**.
- Cliquez sur **Change**.

![Virtualisation imbriquée](images/10-virtualisation-imbriquee.png)

## Étape 8 : Redémarrer l'instance

**Instance state → Start instance**.

![Démarrage](images/11-demarrage-instance.png)

Attendez l'état **Running**.

> ℹ️ L'adresse IP publique **change** à chaque arrêt/démarrage (ici `44.223.5.15` → `18.207.116.88`). Récupérez toujours la nouvelle.

![Instance running](images/12-instance-running.png)

## Étape 9 : Se connecter en SSH

- Cliquez sur **Connect → onglet SSH client** pour obtenir la commande de connexion.

![Infos SSH](images/13-connect-ssh.png)

- Placez-vous dans le dossier qui contient `labkey.pem` :

```bash
chmod 400 labkey.pem        # Linux / macOS uniquement
ssh -i "labkey.pem" ubuntu@<PUBLIC_DNS>
```

- À la première connexion, acceptez l'empreinte du serveur en tapant `yes`.

![Empreinte SSH](images/14-ssh-fingerprint.png)

- Vous êtes connecté à l'instance :

![Connecté](images/15-ssh-connecte.png)

 