# Exercice 01 — Design and implement a virtual network in Azure

## Objectif

Concevoir et déployer l'architecture réseau de **Contoso**, une entreprise fictive migrant ses ressources dans Azure, en créant trois VNets et leurs subnets.

**Contexte :** Microsoft Learn — *Exercise: Design and implement a virtual network in Azure*.  
**Abonnement utilisé :** Azure for Students.  
**Resource Group observé :** `Contoso`.

## 1. Architecture de référence

Le schéma fourni par l'exercice répartit trois VNets entre **Southeast Asia**, **East US** et **West Europe**.

![Architecture proposée par Microsoft Learn](images/01-architecture-vnets-contoso.png)

| VNet | Plage CIDR | Subnets prévus |
|---|---|---|
| `CoreServicesVnet` | `10.20.0.0/16` | `GatewaySubnet` (`10.20.0.0/27`), `SharedServicesSubnet` (`10.20.10.0/24`), `DatabaseSubnet` (`10.20.20.0/24`), `PublicWebServiceSubnet` (`10.20.30.0/24`) |
| `ManufacturingVnet` | `10.30.0.0/16` | `ManufacturingSystemsSubnet` (`10.30.10.0/24`), `SensorSubnet1` (`10.30.20.0/24`), `SensorSubnet2` (`10.30.21.0/24`), `SensorSubnet3` (`10.30.22.0/24`) |
| `ResearchVnet` | `10.40.0.0/16` | `ResearchSystemSubnet` (`10.40.0.0/24`) |

Les trois plages `10.20.0.0/16`, `10.30.0.0/16` et `10.40.0.0/16` ne se chevauchent pas.

## 2. Déploiement réalisé

Les réseaux ont été créés avec **Azure Portal**. Contrairement au schéma d'origine, les trois réseaux visibles ont été déployés en **Austria East**, ce qui correspond aux régions disponibles sur l'abonnement étudiant utilisé.

La capture de validation du VNet `ManufacturingVnet` montre :

- Resource Group : `Contoso` ;
- région : `Austria East` ;
- espace d'adressage : `10.30.0.0/16` ;
- quatre subnets `ManufacturingSystemsSubnet` et `SensorSubnet1/2/3` ;
- Azure Bastion, Azure Firewall et protection réseau DDoS : **Disabled** sur cette configuration.

![Validation de la création du ManufacturingVnet](images/02-manufacturing-vnet-configuration.png)

La liste finale des réseaux Azure affiche bien les trois ressources : **CoreServicesVnet**, **ManufacturingVnet** et **ResearchVnet**, toutes en Austria East.

![Trois VNets visibles dans Azure Portal](images/03-vnets-deployes-azure-portal.png)

## 3. Résultats

| Vérification | Constat | Statut |
|---|---|---|
| Adresse et subnets de `ManufacturingVnet` | Revue de configuration affichée | Confirmé à l'écran |
| Présence des trois VNets dans Azure | Trois noms visibles dans la liste | Confirmé |
| Région des VNets | `Austria East` pour les trois | Confirmé |
| Détails des subnets de `CoreServicesVnet` et `ResearchVnet` | Prévus dans le schéma de référence, pas détaillés dans les captures de portail | Non vérifié individuellement |

## 4. Analyse sécurité

- La segmentation par fonctions (services centraux, fabrication, recherche) facilite l'organisation des ressources, mais ne remplace pas les règles de filtrage.
- L'absence de chevauchement IP est indispensable pour prévoir une interconnexion correcte.
- Les contrôles optionnels désactivés sur l'écran ne signifient pas qu'il existe une vulnérabilité : aucune analyse de trafic ou règle NSG n'est montrée dans cet exercice.

## Conclusion

L'exercice a permis de créer et retrouver **trois VNets** dans un même Resource Group. L'architecture réelle a été adaptée à **Austria East**, sans changer la logique de segmentation prévue. Le DNS privé et les communications entre réseaux seront vérifiés dans l'exercice suivant.

**Nettoyage :** l'état de suppression des ressources n'est pas visible sur les captures ; il devra être vérifié séparément dans Azure Portal.
