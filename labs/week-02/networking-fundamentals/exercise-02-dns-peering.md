# Exercice 02 — Azure Private DNS & VNet Peering

## Objectif

Configurer la résolution de noms privée entre deux VM dans `CoreServicesVnet`, puis relier `CoreServicesVnet` à `ManufacturingVnet` et vérifier la communication **avant / après** peering.

**Supports :** exercices Microsoft Learn *Configure domain name server settings in Azure* et *Connect two Azure virtual networks using ... peering*.  
**Environnement :** Azure for Students, Resource Group `Contoso`, région observée `Austria East`.

## 1. Mise en place des VM de test

Architecture de l'exercice DNS : deux VM situées dans `DatabaseSubnet` et une Private DNS Zone liée au VNet.

![Architecture DNS attendue](images/04-architecture-dns-prive-vms.png)

| VM | Système / taille visibles | VNet / subnet | IP privée |
|---|---|---|---|
| `TestVM1` | Ubuntu 24.04, Standard B2ats v2 | `CoreServicesVnet / DatabaseSubnet` | `10.20.20.4` |
| `TestVM2` | Ubuntu 24.04, Standard B2ats v2 | `CoreServicesVnet / DatabaseSubnet` | `10.20.20.5` |

Azure Portal montre les deux VM **Running**. Une IP publique est aussi attribuée à chacune dans ce lab : cela ne suffit pas à affirmer qu'un port est accessible depuis Internet.

![TestVM1 dans Azure Portal](images/05-testvm1-configuration-azure.png)

![TestVM2 dans Azure Portal](images/06-testvm2-configuration-azure.png)

## 2. Création d'Azure Private DNS

La zone DNS privée `contoso.com` a été configurée avec un **Virtual Network Link** vers `CoreServicesVnet`.

Paramètres visibles :

- **Link name :** `VNetLink` ;
- **Virtual Network :** `CoreServicesVnet` ;
- **Enable auto registration :** activé.

![Configuration du lien entre Private DNS et CoreServicesVnet](images/07-private-dns-vnet-link.png)

La page **Review + Create** valide la configuration de la zone `contoso.com` et indique **1 Virtual Network Link**.

![Validation de la zone DNS privée](images/08-private-dns-zone-validation.png)

Après création, les enregistrements de type **A** sont visibles et marqués `Auto registered = True` :

| Nom DNS | Type | Adresse |
|---|---|---|
| `testvm1.contoso.com` | A | `10.20.20.4` |
| `testvm2.contoso.com` | A | `10.20.20.5` |

La zone possède également un enregistrement SOA.

![Enregistrements DNS automatiques](images/09-private-dns-enregistrements-a.png)

## 3. Validation DNS et connectivité dans le même VNet

Sur les VM, `ifconfig` confirme les IP privées de `eth0` :

![Adresse IP de TestVM1](images/10-testvm1-ifconfig.png)

![Adresse IP de TestVM2](images/11-testvm2-ifconfig.png)

**Depuis TestVM1 :**

```bash
ping TestVM2.contoso.com
nslookup TestVM2.contoso.com
```

Le nom a été résolu en `10.20.20.5` et les 3 requêtes ICMP ont reçu une réponse (**0 % de perte**).

![Résolution et ping TestVM1 vers TestVM2](images/12-testvm1-vers-testvm2-ping-dns.png)

**Depuis TestVM2 :**

```bash
ping TestVM1.contoso.com
nslookup TestVM1.contoso.com
```

Le nom a été résolu en `10.20.20.4` et les 3 requêtes ICMP ont reçu une réponse (**0 % de perte**).

![Résolution et ping TestVM2 vers TestVM1](images/13-testvm2-vers-testvm1-ping-dns.png)

**Résultat :** la résolution DNS privée et la connectivité ICMP entre ces deux VM fonctionnent dans les deux sens.

## 4. Tests entre VNets — avant peering

Une troisième VM, `ManufacturingVM` (nom visible dans le terminal), utilise l'adresse privée `10.30.10.4` du réseau de fabrication.

Sans peering configuré, deux essais sont capturés :

| Source | Destination | Résultat observé |
|---|---|---|
| `TestVM1` (`10.20.20.4`) | `10.30.10.4` | 100 % de perte |
| `ManufacturingVM` (`10.30.10.4`) | `10.20.20.4` | 100 % de perte |

![TestVM1 vers ManufacturingVM avant peering](images/14-avant-peering-testvm1-vers-manufacturing.png)

![ManufacturingVM vers TestVM1 avant peering](images/15-avant-peering-manufacturing-vers-testvm1.png)

**Attention :** ce résultat seul ne prouve pas la cause de la perte ICMP. Il sert ici de **mesure de référence** avant le changement de configuration.

## 5. Création du VNet Peering

Depuis `CoreServicesVnet`, un peering avec `ManufacturingVnet` a été préparé. Les deux liens sont nommés :

- `CoreServicesVnet-to-ManufacturingVnet` ;
- `ManufacturingVnet-to-CoreServicesVnet`.

Les écrans montrent notamment :

- **Virtual network access :** activé dans les deux sens ;
- **Forwarded traffic :** activé dans les deux sens ;
- **Gateway transit / remote gateway :** désactivé dans la configuration finale visible.

![Configuration du peering — réseau distant](images/16-peering-configuration-reseau-distant.png)

![Configuration du peering — réseau local](images/17-peering-configuration-reseau-local.png)

Les deux pages **Peerings** confirment ensuite un état **Connected / Fully Synchronized**.

![Peering connecté côté CoreServicesVnet](images/18-peering-connecte-coreservices-vnet.png)

![Peering connecté côté ManufacturingVnet](images/19-peering-connecte-manufacturing-vnet.png)

## 6. Tests entre VNets — après peering

Les mêmes adresses ont été testées après la mise en place du peering :

| Source | Destination | Résultat observé |
|---|---|---|
| `ManufacturingVM` | `10.20.20.4` (`TestVM1`) | 4 réponses, 0 % de perte |
| `TestVM1` | `10.30.10.4` (`ManufacturingVM`) | 4 réponses, 0 % de perte |

![ManufacturingVM vers TestVM1 après peering](images/20-apres-peering-manufacturing-vers-testvm1.png)

![TestVM1 vers ManufacturingVM après peering](images/21-apres-peering-testvm1-vers-manufacturing.png)

**Résultat :** le peering est opérationnel dans Azure Portal et les VM échangent du trafic ICMP sur leurs **IP privées**, dans les deux sens.

## 7. Synthèse des tests

| Test | Attendu | Résultat obtenu | Statut |
|---|---|---|---|
| `ifconfig` sur les deux VM | Identifier les IP privées | `10.20.20.4` / `10.20.20.5` | OK |
| Zone DNS privée + VNet Link | Zone liée au réseau | `contoso.com` + auto-registration | OK |
| `nslookup` entre les VM | IP correcte | Les deux IP attendues | OK |
| Ping entre VM d'un même VNet | Réponses ICMP | 0 % de perte | OK |
| Ping inter-VNet avant peering | Relever le comportement initial | 100 % de perte | Observé |
| État Azure Peering | `Connected` | `Connected / Fully Synchronized` | OK |
| Ping inter-VNet après peering | Réponses ICMP | 0 % de perte dans les deux sens | OK |

## 8. Analyse sécurité et limites

- **DNS privé :** évite de dépendre d'enregistrements DNS publics pour identifier les VM internes. Le lien vers le VNet détermine les réseaux autorisés à résoudre la zone.
- **Peering :** connecte les espaces d'adressage privés, mais **ne remplace ni les NSG ni un pare-feu**. Autoriser les *forwarded traffic* n'était pas nécessairement requis pour un simple ping direct entre VM : ce paramètre mérite une justification en production.
- **IP publiques :** les deux VM de test en disposent ; leur nécessité et les règles entrantes devraient être revues dans un environnement réel.
- **Périmètre des preuves :** les captures ne montrent pas les règles NSG, les routes effectives, les configurations des pare-feux Linux, ni un test de port applicatif. Elles ne permettent donc pas de conclure sur l'ensemble de la politique de sécurité réseau.
- **Nettoyage :** aucune preuve de suppression du Resource Group ne figure dans la série de captures. Les ressources peuvent être supprimées après les tests pour limiter les coûts, en conservant cette documentation.

## Conclusion

Cette série d'exercices valide **deux apprentissages pratiques** :

1. Les VM d'un même VNet résolvent leurs noms grâce à **Azure Private DNS** avec enregistrement automatique.
2. Deux VNets précédemment non joignables en ICMP peuvent communiquer sur leurs **IP privées** après un peering correctement établi.

Le prochain lab étudiera plus précisément **les mécanismes de contrôle des flux** (NSG et autres services réseau Azure).
