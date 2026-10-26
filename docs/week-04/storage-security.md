# Week 04 — Implement security and manage access for Azure Storage

**Support :** [Microsoft Learn — Implement security and manage access for Azure Storage](https://learn.microsoft.com/en-us/training/modules/implement-storage-account-security/).  
**Thèmes :** paramètres du compte de stockage, autorisation des données, SAS, stored access policies et désactivation de Shared Key.  
**Type de session :** cours théorique, sans exercice pratique réalisé.

Le module présente les contrôles à appliquer au compte de stockage avant de donner accès à ses données. Les exemples d'Azure Functions et de documents Contoso proviennent du cours ; ils ne décrivent pas une infrastructure déployée pendant cette session.

---

## 1. Établir les paramètres de sécurité du compte

Quatre paramètres de **Settings → Configuration** sont étudiés :

| Paramètre | Effet recherché |
|---|---|
| **Secure transfer required** | Refuser HTTP et imposer HTTPS. |
| **Minimum TLS version** | Rejeter les clients utilisant TLS 1.0 ou 1.1 en fixant au moins TLS 1.2. |
| **Allow Blob anonymous access** | Empêcher la lecture publique non authentifiée des blobs. |
| **Allow cross-tenant replication** | Empêcher la réplication d'objets vers un autre tenant lorsqu'elle n'est pas nécessaire. |

Ces réglages sont définis au niveau du **Storage Account**. La désactivation de l'accès anonyme au niveau du compte prévaut sur une configuration publique d'un container. Le cours recommande de vérifier ces paramètres aussi sur les comptes déjà existants.

![Paramètres de sécurité d'un compte de stockage](../../labs/week-04/azure-storage/images/01-storage-account-security-baseline.png)

---

## 2. Choisir un modèle d'autorisation

Le réseau détermine si une requête peut atteindre le stockage ; l'**autorisation** détermine ce que son auteur peut faire sur les données. Trois modèles sont comparés.

| Modèle | Principe | Point de vigilance |
|---|---|---|
| **Shared Key** | Une clé du compte signe les requêtes. | La clé donne un accès très large et sa rotation peut interrompre les applications qui l'utilisent. |
| **Shared Access Signature (SAS)** | Un jeton délègue des permissions sur une durée et un périmètre définis. | Le mode de signature détermine notamment la manière de révoquer l'accès. |
| **Microsoft Entra ID + Azure RBAC** | Une identité reçoit un rôle sur le périmètre nécessaire. | Le rôle doit couvrir les opérations de données requises. |

Les SAS étudiées sont les **service SAS** et **account SAS**, signées avec une clé de compte, ainsi que les **user delegation SAS**, fondées sur Microsoft Entra ID. Pour les blobs, Microsoft recommande de privilégier cette dernière forme lorsqu'une SAS est nécessaire.

Une application Azure peut utiliser une **Managed Identity** avec un rôle tel que `Storage Blob Data Reader` ou `Storage Blob Data Contributor`. Le premier donne la lecture des données Blob ; le second permet aussi leur écriture et leur suppression. L'identité s'authentifie avec un jeton Microsoft Entra, sans clé de stockage conservée dans la configuration de l'application.

![Comparaison des modèles d'autorisation Azure Storage](../../labs/week-04/azure-storage/images/02-storage-authorization-models.png)

---

## 3. Gérer une SAS de service avec une stored access policy

Une **stored access policy** est associée à un container, une queue, une table ou un partage. Elle définit un identifiant, des permissions et des dates de validité. Une **service SAS** peut référencer cette politique au lieu de porter elle-même toutes ces conditions.

Modifier la politique ou la supprimer permet d'agir sur les SAS qui y sont liées, sans rotation de la clé du compte. Azure peut mettre jusqu'à **30 secondes** à appliquer une création ou une modification de politique. Le nombre de politiques est limité à **cinq** par container, queue, table ou partage.

Cette possibilité ne s'applique pas aux **account SAS** ni aux **user delegation SAS**. Pour révoquer ces dernières, Microsoft décrit notamment la révocation des clés de délégation ; un délai lié aux caches peut s'appliquer.

![Cycle de vie d'une SAS liée à une stored access policy](../../labs/week-04/azure-storage/images/03-stored-access-policy-lifecycle.svg)

---

## 4. Désactiver Shared Key après la migration des clients

La désactivation de **Allow storage account key access** bloque les requêtes signées par les clés du compte, y compris les **service SAS** et **account SAS** fondées sur ces clés. Les accès Microsoft Entra ID avec RBAC et les **user delegation SAS** restent utilisables.

Le cours présente une démarche en trois temps :

1. **Détecter** les clients dépendant des clés de compte, avec les métriques de transactions et les journaux Azure Monitor.
2. **Migrer** ces clients vers Microsoft Entra ID, les identités managées et les rôles de données appropriés ; pour les accès délégués, examiner les user delegation SAS.
3. **Désactiver** l'accès par clé après vérification, puis utiliser Azure Policy en mode `Audit` avant un éventuel passage au mode `Deny`.

Les charges **Azure Files** demandent une vérification spécifique avant cette désactivation : certains accès utilisent encore Shared Key et peuvent cesser de fonctionner si l'accès fondé sur l'identité n'a pas été préparé.

![Démarche de détection, migration et désactivation de Shared Key](../../labs/week-04/azure-storage/images/04-shared-key-disable-migration.png)

---

## Points essentiels retenus

1. Les réglages du compte forment un premier niveau de protection pour les données en transit et leur exposition.
2. **Entra ID + RBAC** permet de gérer les accès par identité et par rôle, sans distribuer la clé du compte.
3. Une **stored access policy** apporte un moyen de modifier ou révoquer des *service SAS* liées à une politique.
4. **Shared Key** ne doit être désactivé qu'après avoir identifié et migré les clients qui en dépendent.

**Bilan :** ce module décrit les mécanismes d'accès et une méthode de migration. Les commandes et clics du support sont des exemples étudiés, non des actions exécutées dans mon abonnement.
