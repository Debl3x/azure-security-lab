# Azure Security Lab — Notes

## Week 02 — Networking & Microsoft Entra ID

### Session 01 — Azure Virtual Networking

**Support :** Microsoft Learn — fondamentaux des réseaux virtuels Azure.  
**Périmètre de ces notes :** VNets, adresses IP, DNS, peering et routage. La partie Microsoft Entra ID sera ajoutée après la prochaine session.

L'objectif de cette session est de comprendre comment les ressources Azure communiquent et comment isoler, interconnecter ou filtrer leurs flux réseau.

---

## 1. Azure Virtual Network (VNet)

Un **VNet** est un réseau virtuel privé dans Azure. Il permet aux ressources de communiquer entre elles, vers Internet ou vers une infrastructure *on-premises*.

Principales possibilités :

- **Azure ↔ Azure :** communication dans un VNet, entre VNets (*peering*) ou vers des services Azure (*service endpoints* et *private endpoints*).
- **Azure ↔ Internet :** accès via IP publique, NAT Gateway ou équilibreur de charge public selon le besoin.
- **Azure ↔ On-premises :** VPN point-to-site, VPN site-to-site ou ExpressRoute.
- **Filtrage :** Network Security Groups (NSG) et équipements de sécurité virtuels (NVA).
- **Routage :** routes Azure par défaut, tables de routage personnalisées et routes BGP.

### Adressage privé et subnets

Un VNet possède un ou plusieurs blocs d'adresses en notation **CIDR** (`10.20.0.0/16`, par exemple). Chaque **subnet** utilise une plage incluse dans celle de son VNet.

| Plage privée RFC 1918 | Écriture CIDR |
|---|---|
| `10.0.0.0` à `10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0` à `172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0` à `192.168.255.255` | `192.168.0.0/16` |

Exemple de segmentation :

```text
VNet : 10.20.0.0/16
  ├── subnet-services : 10.20.10.0/24
  └── subnet-database : 10.20.20.0/24
```

**Bonnes pratiques :**

- Utiliser des plages cohérentes et **sans chevauchement**, surtout si des réseaux doivent être interconnectés.
- Séparer les charges de travail selon leur rôle et leurs besoins de sécurité.
- Prévoir les sous-réseaux spécifiques demandés par certains services Azure (ex. `GatewaySubnet`).
- Ne pas considérer un subnet comme un pare-feu : le filtrage dépend notamment des NSG et des autres contrôles réseau.

---

## 2. IP publiques et privées

- **Private IP :** utilisée pour la communication interne au réseau ; elle n'est pas directement routable depuis Internet.
- **Public IP :** adresse dédiée permettant, selon les règles en place, d'exposer un service vers Internet.
- **NAT :** permet notamment à des ressources privées de communiquer vers Internet sans IP publique propre.

Les IP publiques Azure sont des ressources pouvant être associées à une interface réseau de VM, un Load Balancer, une NAT Gateway, un VPN Gateway, Azure Firewall ou Azure Bastion.

### Allocation et sécurité

- **Dynamique :** l'adresse peut changer selon le cycle de vie de la ressource (cas présenté dans le cours).
- **Statique :** l'adresse reste attribuée tant que la ressource IP publique et sa configuration sont conservées.
- **SKU Standard :** allocation statique, prise en charge des zones de disponibilité et modèle sécurisé par défaut pour le trafic entrant. Les accès entrants doivent être explicitement permis par les contrôles réseau adaptés, notamment les NSG.

**À retenir :** les IP publiques **Basic SKU ont été retirées le 30 septembre 2025** ; on utilise désormais le SKU Standard pour de nouveaux déploiements.

Du point de vue sécurité, **posséder une IP publique n'implique pas que tous les ports sont accessibles** : l'exposition réelle dépend des règles et services configurés.

---

## 3. Résolution DNS dans Azure

Le **DNS** associe un nom (`testvm2.contoso.com`) à une adresse IP (`10.20.20.5`). Azure propose deux usages distincts.

| Service | Utilisation |
|---|---|
| **Azure DNS (public)** | Héberger une zone DNS publique, avec délégation du domaine depuis son registrar |
| **Azure Private DNS** | Résoudre des noms privés à partir des réseaux virtuels autorisés à utiliser la zone |

### DNS public

Une zone hébergée dans Azure DNS contient ses enregistrements (A, NS, etc.). Pour rendre le domaine public utilisable, on délègue le domaine depuis le domaine parent vers les serveurs DNS attribués par Azure. **Azure DNS n'est pas un registrar.**

### DNS privé

Une **Private DNS Zone** permet de résoudre des noms internes sans installer de serveur DNS personnel.

- Un **Virtual Network Link** associe la zone à un VNet.
- L'**auto-registration** peut créer automatiquement des enregistrements de noms pour les VM éligibles du VNet lié.
- Une zone privée peut servir à plusieurs VNets lorsque les liens nécessaires sont configurés.
- Les enregistrements privés ne sont pas publiés sur le DNS public d'Internet.

**Exemple du lab :** `contoso.com`, avec `testvm1 → 10.20.20.4` et `testvm2 → 10.20.20.5`.

---

## 4. VNet Peering

Le **VNet Peering** relie deux VNets pour permettre des communications privées via le réseau Microsoft, **sans passer par l'Internet public**.

- **Regional Peering :** VNets situés dans une même région.
- **Global VNet Peering :** VNets situés dans des régions différentes.
- Le peering facilite les échanges à faible latence et ne nécessite pas l'arrêt des ressources.
- Des réseaux de différents abonnements ou tenants peuvent être reliés si les conditions et autorisations sont réunies.

### Options importantes

- **Allow virtual network access :** autorise les communications réseau entre les VNets selon les règles applicables.
- **Allow forwarded traffic :** permet d'accepter du trafic transféré par un équipement intermédiaire.
- **Gateway transit / remote gateway :** options de partage d'une passerelle entre VNets, sous conditions.

**Sécurité :** le peering fournit une connectivité, **pas une autorisation illimitée**. Les NSG, le routage et la configuration des workloads continuent de contrôler les communications. Les espaces d'adresses ne doivent pas se chevaucher.

---

## 5. Routage Azure

Azure génère automatiquement des **routes système** pour les subnets d'un VNet.

| Destination | Next hop typique |
|---|---|
| Plage d'adresses du VNet | `Virtual network` |
| `0.0.0.0/0` (route par défaut) | `Internet` |
| Plages privées non couvertes par une route plus spécifique | `None` (abandon) |

Certaines fonctions ajoutent des routes supplémentaires : peering, VPN Gateway ou service endpoints.

### User-Defined Routes (UDR)

Les **UDR** permettent de personnaliser le trajet des paquets. Une table de routage peut être associée à un subnet.

**Next hops utiles :**

- `Virtual appliance` : acheminer du trafic via un firewall / une NVA.
- `Virtual network gateway` : acheminer via une passerelle VPN.
- `Virtual network` : acheminer dans le réseau virtuel.
- `Internet` : acheminer vers Internet.
- `None` : abandonner le trafic.

**Azure Route Server** facilite l'échange dynamique de routes via **BGP** entre une NVA et le réseau Azure.

Pour diagnostiquer une communication impossible, consulter les **Effective routes** d'une interface réseau dans Azure Portal, puis vérifier les NSG et le système invité.

---

## Points essentiels retenus

1. **VNet + subnets** : organiser l'adressage et segmenter les ressources Azure.
2. **Public IP ≠ accès autorisé** : l'exposition dépend aussi des règles de sécurité.
3. **Private DNS Zone + VNet Link** : résoudre des noms privés entre ressources Azure.
4. **VNet Peering** : créer une connectivité privée entre réseaux distincts.
5. **Routes + NSG** : comprendre à la fois *où le trafic va* et *s'il est permis*.

### Application pratique

Cette session comprend des exercices de **création de VNets**, de **résolution DNS privée** et de **peering avec tests avant / après** :

- [Exercice 01 — Design and implement a virtual network](../../labs/week-02/networking-fundamentals/exercise-01-vnets.md)
- [Exercice 02 — Private DNS & VNet Peering](../../labs/week-02/networking-fundamentals/exercise-02-dns-peering.md)

---

### Session 02 — Guided Project : Secure Access to Workloads

**Projet Microsoft Learn :** *Configure Secure Access to Workloads with Azure Virtual Networking Services*.

## Objectif

Sécuriser les communications de workloads Azure au moyen des services réseau natifs.

**Manipulations :**

- Création de `app-vnet` et `hub-vnet`, puis configuration du peering.
- Déploiement de deux VM et configuration d'un **ASG** et d'un **NSG**.
- Mise en place d'**Azure Firewall** et de règles applicatives / réseau.
- Création d'une **route personnalisée** pour le trafic sortant.
- Configuration d'une **Private DNS Zone**, de son lien VNet et de ses enregistrements.

**Lab documenté :** [Exercice 03 — Guided Project : Secure Access to Workloads](../../labs/week-02/networking-fundamentals/exercise-03-secure-workloads.md).

## Bilan

Ce Guided Project m'a permis de combiner segmentation, filtrage, routage et DNS privé dans une architecture Azure. Les tests fonctionnels restent à effectuer séparément.

**Prochaine étape :** Microsoft Entra ID.
