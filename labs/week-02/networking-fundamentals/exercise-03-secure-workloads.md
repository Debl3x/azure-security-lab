# Exercice 03 — Guided Project : Configure Secure Access to Workloads with Azure Virtual Networking Services

## Objectif

Configurer un réseau Azure permettant de **séparer des workloads, contrôler les accès réseau et gérer les communications sortantes**.

**Support :** Guided Project Microsoft Learn — *Configure Secure Access to Workloads with Azure Virtual Networking Services*.  
**Environnement :** Azure for Students, Resource Group `RG1`, région **Austria East** (au lieu de *East US* sur les schémas du cours).

## 1. Réseaux virtuels et peering

L'architecture se compose de deux réseaux :

| VNet | Adresse | Subnets |
|---|---|---|
| `app-vnet` | `10.1.0.0/16` | `frontend` (`10.1.0.0/24`), `backend` (`10.1.1.0/24`) |
| `hub-vnet` | `10.0.0.0/16` | `AzureFirewallSubnet` (`10.0.0.0/26`) |

Les réseaux utilisent des plages privées distinctes et sont reliés par un **VNet peering**. Le portail affiche le peering `hub-to-app-vnet` à l'état `Connected`.

![Architecture du Guided Project](images/22-architecture-app-vnet-hub-vnet-adressage.png)

![Configuration d'app-vnet](images/23-app-vnet-creation-frontend-backend.png)

![Configuration de hub-vnet et AzureFirewallSubnet](images/24-hub-vnet-creation-azurefirewallsubnet.png)

![Peering connecté](images/25-peering-app-vnet-hub-vnet-connecte.png)

## 2. VM, ASG et NSG

Deux machines virtuelles, `VM1` (frontend) et `VM2` (backend), sont déployées à l'aide d'un template ARM depuis **Azure Cloud Shell PowerShell**. Le déploiement affiche `ProvisioningState : Succeeded`.

- Un **Application Security Group**, `app-frontend-asg`, est associé à `VM1` pour identifier logiquement le workload frontend.
- Un **Network Security Group**, `app-vnet-nsg`, est associé au subnet `backend`.
- Une règle entrante `AllowSSH` de priorité `100` est configurée pour autoriser `TCP/22`, avec `Any` comme source et `app-frontend-asg` comme destination.

![Architecture ASG et NSG](images/26-architecture-asg-nsg-frontend-backend.png)

![Déploiement du template ARM](images/27-cloud-shell-deploiement-arm-vm1-vm2.png)

![Création de l'ASG app-frontend-asg](images/28-asg-app-frontend-creation.png)

![Association de VM1 à l'ASG](images/29-vm1-association-app-frontend-asg.png)

![Création du NSG app-vnet-nsg](images/30-nsg-app-vnet-creation.png)

![Association du NSG au subnet backend](images/31-nsg-association-subnet-backend.png)

![Règle NSG AllowSSH](images/32-nsg-regle-allowssh-asg-port22.png)

**À retenir :** l'ASG sert à regrouper des ressources par rôle ; c'est le NSG qui applique les règles de filtrage. Dans les captures, le NSG est lié au `backend`, tandis que l'ASG de la règle SSH désigne `VM1` sur le `frontend` : son effet sur VM1 n'est donc pas démontré.

## 3. Azure Firewall et routage

Un sous-réseau `AzureFirewallSubnet` (`10.1.63.0/26`) est ajouté à `app-vnet` pour héberger **Azure Firewall Standard**, avec la policy `fw-policy`.

Deux règles sont visibles dans cette policy :

- `AllowAzurePipelines` : règle applicative ;
- `AllowDns` : règle réseau.

Une table de routage `app-vnet-firewall-rt` est associée aux subnets `frontend` et `backend`. Elle contient la route personnalisée `outbound-firewall` :

```text
Destination : 0.0.0.0/0
Next hop    : Virtual appliance
Adresse     : 10.1.63.4
```

Cette configuration vise à diriger le trafic sortant concerné vers le pare-feu. L'adresse de next hop est celle **saisie dans le formulaire** ; les captures ne montrent pas les routes effectives ni un test de passage du trafic.

![Architecture avec Azure Firewall](images/33-architecture-azure-firewall-app-vnet.png)

![Configuration du subnet AzureFirewallSubnet dans app-vnet](images/34-app-vnet-azurefirewallsubnet-10-1-63.png)

![Configuration d'Azure Firewall Standard](images/35-azure-firewall-standard-fw-policy-deploiement.png)

![Règles applicatives de la policy](images/36-fw-policy-regle-application-azure-pipelines.png)

![Règle réseau DNS de la policy](images/37-fw-policy-regle-reseau-dns.png)

![Architecture du routage vers Azure Firewall](images/38-architecture-route-table-vers-firewall.png)

![Création de la table de routage](images/39-route-table-app-vnet-firewall-creation.png)

![Association de la table de routage aux subnets](images/40-route-table-association-frontend-backend.png)

![Route par défaut vers le firewall](images/41-route-outbound-firewall-udr-0-0-0-0.png)

## 4. Azure Private DNS

Une zone DNS privée `private.contoso.com` est créée et liée à `app-vnet` via `app-vnet-link`, avec **l'enregistrement automatique** activé.

Les enregistrements A visibles sont :

| Nom | Adresse privée |
|---|---|
| `vm1.private.contoso.com` | `10.1.0.4` |
| `vm2.private.contoso.com` | `10.1.1.4` |
| `backend.private.contoso.com` | `10.1.1.5` |

Le nom `backend` a été ajouté manuellement et ne pointe pas sur la même IP que `VM2` : cela ne constitue pas nécessairement une erreur, mais la ressource correspondant à `10.1.1.5` n'est pas identifiable sur ces captures.

![Architecture de la zone DNS privée](images/42-architecture-private-dns-zone.png)

![Création de la zone DNS private.contoso.com](images/43-private-dns-zone-private-contoso-creation.png)

![Lien entre la zone privée et app-vnet](images/44-private-dns-link-app-vnet-autoregistration.png)

![Création de l'enregistrement A backend](images/45-private-dns-record-backend-10-1-1-5.png)

![Enregistrements DNS privés](images/46-private-dns-recordsets-vm1-vm2.png)



## 5. Vérifications du lab

### Connectivité entre VM1 et VM2

Le ping de VM1 vers VM2 (`10.1.1.4`) fonctionne : **4 paquets reçus, 0 % de perte**.

![Test de connectivité VM1 vers VM2](images/47-test-connectivite-vm1-vm2.png)

### Résolution DNS privée

La résolution de `backend.private.contoso.com` via le DNS Azure (`168.63.129.16`) retourne correctement l'adresse `10.1.1.5`.

![Test de résolution DNS privée](images/48-test-resolution-dns-prive.png)

### Accès HTTPS sortant

Le test `curl` vers `www.microsoft.com` établit une connexion TCP sur le port 443, mais échoue lors de la négociation TLS (`SSL_ERROR_SYSCALL`). Un blocage par le pare-feu est possible, mais non confirmé.

![Test HTTPS sortant](images/49-test-filtrage-https-firewall.png)

## Bilan

Ce Guided Project m'a permis de manipuler **VNet peering, ASG, NSG, Azure Firewall, routes personnalisées et DNS privé** dans une même architecture.

Les captures 47 à 49 confirment la connectivité ICMP et la résolution DNS privée. La connexion TCP vers le port 443 aboutit, puis la négociation TLS échoue. Il faudrait consulter les routes effectives et les journaux du pare-feu pour déterminer la cause de cet échec.
