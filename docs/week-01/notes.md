# Azure Security Lab — Notes

## Week 01 — Azure Fundamentals

### Session 01 — Cloud Concepts

Cette première session était consacrée aux concepts fondamentaux du Cloud avant de commencer la manipulation concrète de Microsoft Azure.

L'objectif était principalement de comprendre :

- les différents modèles de déploiement Cloud ;
- le modèle de responsabilité partagée ;
- les notions de disponibilité, scalabilité et élasticité ;
- les avantages opérationnels du Cloud ;
- les modèles IaaS, PaaS et SaaS ;
- la manière dont les responsabilités évoluent entre le client et le fournisseur Cloud.

---

## 1. Modèle de responsabilité partagée

Dans un environnement Cloud, la responsabilité de la sécurité et de l'administration est répartie entre :

- le client ;
- le fournisseur Cloud ;
- ou les deux selon le type de service utilisé.

Plus on passe d'une infrastructure traditionnelle vers du SaaS, plus une partie importante de l'infrastructure est administrée par le fournisseur.

### On-Premises

Dans une infrastructure On-Premises, l'organisation gère pratiquement toute la pile :

- données ;
- comptes et identités ;
- applications ;
- contrôles réseau ;
- systèmes d'exploitation ;
- infrastructure ;
- datacenter ;
- équipements physiques.

Le niveau de contrôle est maximal, mais la responsabilité l'est également.

### IaaS

En Infrastructure as a Service, le fournisseur prend principalement en charge :

- les datacenters ;
- les serveurs physiques ;
- une partie de l'infrastructure sous-jacente.

Le client reste responsable notamment :

- du système d'exploitation ;
- des applications ;
- des données ;
- des identités ;
- de nombreux contrôles de sécurité.

### PaaS

En Platform as a Service, davantage de composants sont administrés par le fournisseur.

Le client peut se concentrer davantage sur :

- son application ;
- ses données ;
- ses identités et accès.

Le système d'exploitation et l'infrastructure sous-jacente sont principalement administrés par le fournisseur.

### SaaS

En Software as a Service, l'application est principalement administrée par le fournisseur.

Le client reste néanmoins responsable de certains éléments essentiels, notamment :

- ses données ;
- ses comptes ;
- ses identités ;
- ses accès.

Même en SaaS, la sécurité n'est donc jamais entièrement transférée au fournisseur.

![Shared Responsibility Model](../../labs/week-01/images/01-shared-responsibility-model.png)

---

## 2. Modèles de déploiement Cloud

### Private Cloud

Infrastructure dédiée à une seule organisation.

Avantages :

- contrôle important ;
- maîtrise de la sécurité ;
- ressources dédiées.

Inconvénients :

- coûts plus importants ;
- administration plus complexe ;
- moins de bénéfices liés à la mutualisation du Cloud public.

### Public Cloud

Les ressources sont fournies par un Cloud Provider.

Caractéristiques :

- provisionnement rapide ;
- paiement selon l'utilisation ;
- infrastructure administrée par le fournisseur ;
- possibilité d'augmenter ou réduire rapidement les ressources.

### Hybrid Cloud

Le Cloud hybride combine :

- une infrastructure privée ;
- une infrastructure Cloud publique.

Cela permet par exemple de conserver certains services sensibles dans une infrastructure privée tout en utilisant les ressources du Cloud public pour d'autres charges.

### Multicloud

Une architecture multicloud utilise plusieurs fournisseurs Cloud.

Exemple :

- Microsoft Azure ;
- AWS ;
- Google Cloud.

Cette approche peut permettre d'utiliser les points forts de plusieurs fournisseurs mais augmente également la complexité de gestion et de sécurité.

![Cloud Deployment Models](../../labs/week-01/images/02-cloud-deployment-models.png)

---

## 3. CapEx et OpEx

Une infrastructure traditionnelle nécessite généralement de prévoir et d'acheter des ressources avant de les utiliser.

Cela peut provoquer :

- une surcapacité ;
- des ressources inutilisées ;
- ou au contraire un manque de capacité.

Le Cloud permet davantage d'adapter les ressources à la demande réelle.

Cela permet de passer progressivement d'un modèle fortement basé sur des investissements initiaux à un modèle basé sur la consommation.

L'objectif est d'éviter de payer durablement pour des capacités inutilisées.

![Capacity Planning](../../labs/week-01/images/03-capacity-planning.png)

---

## 4. Haute disponibilité

La haute disponibilité consiste à maintenir un service accessible malgré certaines pannes ou perturbations.

Les fournisseurs Cloud proposent différents niveaux de disponibilité associés à des SLA.

Exemples vus durant la session :

| Disponibilité | Temps d'indisponibilité approximatif par an |
|---|---:|
| 99 % | 3,65 jours |
| 99,9 % | 8,76 heures |
| 99,99 % | 52,6 minutes |

Une disponibilité plus élevée réduit le temps d'interruption potentiel, mais peut également augmenter le coût de l'architecture.

![High Availability](../../labs/week-01/images/04-high-availability.png)

---

## 5. Scalabilité

La scalabilité permet d'adapter la capacité d'une infrastructure à la demande.

Deux approches principales existent.

### Vertical Scaling

Augmenter la puissance d'une ressource existante.

Exemple :

```text
VM
 ↓
Ajout CPU / RAM
 ↓
VM plus puissante
```

On parle souvent de scale up ou scale down.

### Horizontal Scaling

Ajouter ou supprimer plusieurs instances.

Exemple :

```text
1 VM
 ↓
3 VM
```

On parle alors de scale out ou scale in.

Le Cloud facilite ces mécanismes car les ressources peuvent être créées et supprimées dynamiquement.

![Scalability](../../labs/week-01/images/05-scalability.png)

---

## 6. Élasticité

L'élasticité va plus loin que la simple possibilité de redimensionner une infrastructure.

Une infrastructure élastique peut adapter sa capacité à l'évolution de la demande.

Exemple :

```text
Faible trafic
    ↓
Peu de ressources

Pic de trafic
    ↓
Augmentation automatique des ressources

Retour à la normale
    ↓
Réduction des ressources
```

Cela permet notamment de limiter les coûts liés aux ressources inutilisées.

---

## 7. Fiabilité

La fiabilité correspond à la capacité d'un système à :

- résister aux pannes ;
- récupérer après une panne ;
- continuer à fournir son service.

Le Cloud permet notamment de répartir les ressources entre plusieurs infrastructures ou régions.

Si une partie de l'infrastructure devient indisponible, une autre peut continuer à assurer le service.

![Reliability](../../labs/week-01/images/06-reliability.png)

---

## 8. Prédictibilité

Le Cloud permet également d'améliorer la prédictibilité.

Deux dimensions principales ont été vues.

### Performance

Certains mécanismes permettent d'adapter automatiquement les performances :

- autoscaling ;
- load balancing ;
- haute disponibilité.

### Coût

Les outils Cloud permettent également de mieux surveiller et anticiper les dépenses :

- suivi de consommation ;
- analytics ;
- calculateur de prix.

![Predictability](../../labs/week-01/images/07-predictability.png)

---

## 9. Sécurité et gouvernance

Le Cloud introduit des mécanismes permettant d'appliquer des standards à grande échelle.

La gouvernance permet notamment :

- d'appliquer des standards techniques ;
- d'auditer les ressources ;
- d'identifier les ressources non conformes ;
- de mettre à jour les environnements ;
- de gérer certaines protections de sécurité à grande échelle.

Le niveau de responsabilité dépend cependant toujours du modèle de service utilisé.

En IaaS, le client conserve généralement davantage de responsabilités de sécurité qu'en PaaS ou SaaS.

![Security and Governance](../../labs/week-01/images/08-security-governance-cloud.png)

---

## 10. Gestion automatique des ressources Cloud

Les plateformes Cloud disposent de différents mécanismes permettant de gérer les ressources :

- autoscaling ;
- monitoring ;
- alertes ;
- templates ;
- remplacement ou récupération de ressources défaillantes.

L'objectif est notamment d'automatiser certaines opérations qui nécessiteraient beaucoup plus d'interventions manuelles dans une infrastructure traditionnelle.

![Management of the Cloud](../../labs/week-01/images/09-management-of-cloud.png)

---

## 11. Outils de gestion du Cloud

Les ressources Cloud peuvent être administrées de plusieurs manières.

### Web Portal

Interface graphique permettant de créer, modifier et surveiller les ressources.

Dans Azure, il s'agit notamment du portail Azure.

### CLI

Administration en ligne de commande.

Dans Azure :

```text
Azure CLI
```

avec des commandes utilisant généralement :

```text
az ...
```

### API

Les ressources peuvent également être administrées programmatiquement via des API.

### PowerShell

Microsoft fournit également des outils PowerShell permettant d'automatiser l'administration Azure.

![Management in the Cloud](../../labs/week-01/images/10-management-in-cloud.png)

---

## 12. Sustainability

Une infrastructure Cloud correctement gérée peut réduire les ressources inutilement consommées.

Le cycle observé peut être résumé par :

```text
Right-size
    ↓
Automate
    ↓
Optimize
    ↓
Monitor
    ↓
Right-size
```

### Right-size

Adapter les ressources à la demande réelle.

### Automate

Arrêter, réduire ou supprimer automatiquement certaines ressources inutilisées.

### Optimize

Choisir des services et configurations adaptés.

### Monitor

Surveiller :

- utilisation ;
- performances ;
- consommation ;
- dépenses.

![Sustainability](../../labs/week-01/images/11-sustainability-cloud.png)

---

## 13. IaaS, PaaS et SaaS

La différence entre ces modèles repose principalement sur la répartition de la responsabilité entre le client et le fournisseur.

![Cloud Service Types](../../labs/week-01/images/12-cloud-service-types-comparison.png)

### IaaS — Infrastructure as a Service

Le client conserve un contrôle important.

Il gère notamment :

- applications ;
- données ;
- runtime ;
- middleware ;
- système d'exploitation.

Le fournisseur prend principalement en charge :

- serveurs physiques ;
- stockage physique ;
- réseau physique.

Cas d'utilisation typiques :

- migration Lift-and-Shift ;
- environnements de développement ;
- environnements de test ;
- besoin de contrôle important sur le système.

Exemple Azure :

```text
Azure Virtual Machines
```

![IaaS](../../labs/week-01/images/13-iaas.png)

### PaaS — Platform as a Service

Le fournisseur administre une plus grande partie de la plateforme.

Le client se concentre principalement sur :

- son application ;
- ses données.

Cela réduit les tâches liées à l'administration du système d'exploitation et de l'infrastructure.

Cas d'utilisation :

- développement d'applications Cloud ;
- plateformes applicatives ;
- analytics.

Exemple Azure :

```text
Azure App Service
```

![PaaS](../../labs/week-01/images/14-paas.png)

### SaaS — Software as a Service

L'utilisateur consomme directement une application gérée par le fournisseur.

Le fournisseur administre notamment :

- l'application ;
- le runtime ;
- le middleware ;
- le système d'exploitation ;
- les serveurs ;
- le stockage ;
- l'infrastructure réseau.

Le client reste cependant responsable de ses données, comptes et accès.

Exemples :

```text
Microsoft 365
Teams
Outlook
```

![SaaS](../../labs/week-01/images/15-saas.png)
