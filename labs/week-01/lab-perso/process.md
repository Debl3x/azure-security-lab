
# Lab personnel 01 — Déploiement d'une VM Linux Azure

## Objectif

Déployer une première infrastructure sur Microsoft Azure depuis le portail graphique et établir une connexion SSH à une VM Linux.

## 1. Environnement

| Élément | Configuration |
|---|---|
| Abonnement | Azure for Students |
| Resource Group | `lab-perso-alexis` |
| Région du Resource Group | Switzerland North |
| Région de la VM | Austria East |
| Machine virtuelle | `ubuntu-lab` |
| Système | Ubuntu Server 24.04 LTS |
| Taille | Standard B2ats v2 |
| CPU | 2 vCPU |
| RAM | 1 Gio |
| Authentification | Clé privée SSH |
| Utilisateur | `azureuser` |

## 2. Création du réseau virtuel

Un premier réseau virtuel `virtual-network-alexis` a été créé dans la région Switzerland North.

Configuration initiale :

- Réseau : `192.168.56.0/24`
- Sous-réseau : `default`

![Configuration VNet](../images/24-vnet-configuration.png)

Le déploiement de ce premier VNet a réussi.

![Déploiement VNet](../images/25-vnet-deployment.png)

![Resource Group initial](../images/26-resource-group-initial.png)

## 3. Déploiement de la VM

La machine virtuelle a finalement été déployée en Austria East, les disponibilités de services et de tailles de VM étant limitées sur l'abonnement Azure for Students.

L'infrastructure utilisée pour la VM est la suivante :

```text
Resource Group : lab-perso-alexis
            |
        Austria East
            |
    vnet-austriaeast-1
            |
    snet-austriaeast-1
            |
      Network Interface
            |
         ubuntu-lab
            |
       Ubuntu 24.04
            |
       Public IP + NSG
```

Les ressources ont été créées depuis le portail Azure, sans commandes CLI de déploiement.

Le déploiement de la VM a également créé plusieurs ressources associées :

- Interface réseau
- Adresse IP publique
- Network Security Group
- Disque système
- Clé SSH Azure
- Virtual Network et Subnet

![Ressources déployées](../images/27-resource-group-final.png)

### Configuration réseau de la VM

| Paramètre | Valeur |
|---|---|
| VNet | `vnet-austriaeast-1` |
| Subnet | `snet-austriaeast-1` |
| IP privée | `172.16.0.4` |
| IP publique | `68.210.202.140` |
| Port SSH | `22` |

![VM Overview](../images/28-vm-overview.png)

![Public IP](../images/29-public-ip.png)

## 4. Connexion SSH

L'objectif était de se connecter depuis une machine Windows à la VM Ubuntu distante.

Azure fournit plusieurs méthodes de connexion, notamment SSH natif, Azure CLI et Azure Bastion.

![Configuration SSH](../images/30-ssh-configuration.png)

![Méthodes de connexion](../images/31-connection-methods.png)

### Commande utilisée

Depuis PowerShell :

```powershell
ssh -i .\ubuntu-lab_key.pem azureuser@68.210.202.140
```

### Problème rencontré

La première tentative a échoué :

```text
WARNING: UNPROTECTED PRIVATE KEY FILE!
Permissions for '.\ubuntu-lab_key.pem' are too open.
Permission denied (publickey).
```

Le fichier de clé privée disposait de permissions Windows trop larges.

### Correction

```powershell
icacls ".\ubuntu-lab_key.pem" /inheritance:r

icacls ".\ubuntu-lab_key.pem" /remove:g "*S-1-5-32-545"

icacls ".\ubuntu-lab_key.pem" /grant:r "${env:USERNAME}:(R)"
```

Ces commandes permettent de retirer l'héritage des permissions, supprimer l'accès du groupe Utilisateurs et autoriser la lecture pour le compte local.

Après correction, la connexion SSH a réussi.

![Connexion SSH réussie](../images/32-ssh-success.png)

## 5. Vérification de la VM

Une fois connecté à Ubuntu, j'ai exécuté :

```bash
uname -a
```

Résultat observé :

```text
Linux ubuntu-lab 6.17.0-1022-azure x86_64 GNU/Linux
```

Cette commande permet de vérifier le noyau Linux et l'architecture du système.

La session SSH confirmait également :

- Ubuntu 24.04.4 LTS
- Interface réseau `eth0`
- Adresse privée `172.16.0.4`
- Connexion distante opérationnelle

![Vérification Linux](../images/33-linux-verification.png)

## 6. Difficultés et observations

### Restrictions régionales Azure for Students

Plusieurs régions et tailles de VM étaient indisponibles pour l'abonnement étudiant.

La région Austria East a finalement permis le déploiement de la VM.

### Région du Resource Group

Le Resource Group était localisé en Switzerland North alors que la VM et ses ressources réseau étaient en Austria East.

Cela montre qu'un Resource Group et les ressources qu'il contient ne doivent pas nécessairement être situés dans la même région.

### Gestion automatique des ressources

Le portail Azure facilite le déploiement en proposant automatiquement plusieurs ressources nécessaires au fonctionnement de la VM.

Il reste cependant important de comprendre les dépendances entre ces ressources, notamment le VNet, le Subnet, la NIC, le NSG, le disque et l'adresse IP publique.

### Permissions SSH

Une clé privée SSH ne doit pas être accessible à d'autres utilisateurs non autorisés.

Les permissions du fichier local doivent être correctement configurées avant son utilisation.

## 7. Résultats

| Test | Résultat |
|---|---|
| Création Resource Group | Réussi |
| Création du premier VNet | Réussi |
| Déploiement VM Ubuntu | Réussi |
| Attribution IP publique | Réussi |
| Connexion SSH initiale | Échec — permissions |
| Correction des permissions SSH | Réussi |
| Connexion SSH après correction | Réussi |
| Vérification du noyau Linux | Réussi |

## 8. Nettoyage

Le nettoyage de l'environnement consiste à supprimer le Resource Group `lab-perso-alexis` depuis le portail Azure.

Cette opération supprime les ressources contenues dans ce groupe.

La clé privée SSH conservée localement sur Windows doit être supprimée séparément si elle n'est plus nécessaire.

**Attention :** aucun fichier de clé privée ou secret n'est conservé dans ce dépôt GitHub.

## Conclusion

Ce premier lab m'a permis de créer une infrastructure Azure et d'accéder à une VM Ubuntu depuis Windows.

J'ai également découvert les contraintes régionales d'Azure for Students, les ressources réseau automatiquement créées par le portail et l'importance des permissions sur les clés privées SSH.

Les prochains labs permettront d'approfondir les réseaux, les NSG, les identités et les permissions Azure.
