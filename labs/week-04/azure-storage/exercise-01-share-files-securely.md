# Exercice 01 — Guided Project : Share files securely

## Objectif

Mettre en place un **partage temporaire de fichier** avec **Azure Blob Storage**, en utilisant un container privé, une **stored access policy** et une **Shared Access Signature (SAS)** en lecture seule. Vérifier ensuite l'accès avec et sans SAS, révoquer le partage et préparer une règle de suppression automatique des fichiers.

**Support :** [Microsoft Learn — Guided Project: Share files securely](https://learn.microsoft.com/en-us/training/modules/guided-project-share-files-securely/).  
**Abonnement :** `Azure for Students`.  
**Région :** `Austria East`.  
**Cours associé :** [Week 04 — Implement security and manage access for Azure Storage](../../../docs/week-04/storage-security.md).

## 1. Architecture et ressources utilisées

Le scénario simule l'échange d'un rapport avec un **partenaire externe**, sans autoriser l'accès public anonyme au fichier. Le partenaire reçoit un lien SAS limité à la lecture ; une politique d'accès stockée permet ensuite de retirer cette autorisation.

![Architecture du partage sécurisé avec SAS et gestion du cycle de vie](images/13-architecture-secure-file-sharing-sas-lifecycle.png)

| Ressource / paramètre | Valeur observée | Fonction |
|---|---|---|
| Resource Group | `rg-gp-file-exchange` | Regroupement des ressources du projet |
| Storage Account | `stgpfilexchgad1` | Hébergement des fichiers Blob |
| Région | `Austria East` | Localisation du compte de stockage |
| Performance / réplication | `Standard` / `LRS` | Stockage standard à redondance locale |
| Container | `partner-drop` | Espace privé de partage |
| Blob | `monthly-report.txt` | Rapport fictif partagé |
| Stored access policy | `partner-read-policy` | Permissions et durée du lien SAS |
| SAS | Lecture seule, `HTTPS only` | Accès temporaire au blob |
| Lifecycle rule | `delete-shared-files` | Suppression prévue après 30 jours sans modification |

Le compte de stockage utilise le niveau d'accès **Hot**. La configuration de création indique un **accès réseau public activé depuis tous les réseaux**, mais l'**accès anonyme aux blobs est désactivé**. La protection observée repose donc ici sur le contrôle d'autorisation, et non sur une restriction réseau.

## 2. Exercice 1 — Créer le stockage et charger un fichier

### 2.1. Préparer le Storage Account

Dans **Storage center → Blob Storage → Create a storage account**, la page **Review + create** présente les paramètres suivants :

- **Resource Group :** `rg-gp-file-exchange` ;
- **Storage Account :** `stgpfilexchgad1` ;
- **Location :** `Austria East` ;
- **Performance :** `Standard` ;
- **Replication :** `Locally redundant storage (LRS)` ;
- **Access tier :** `Hot` ;
- **Public network access :** `Enabled from all networks`.

![Récapitulatif de création du Storage Account](images/14-storage-account-review-configuration.png)

La présence du compte de stockage dans les captures suivantes confirme qu'il a été créé après cet écran de validation.

### 2.2. Créer le container privé

Dans **Storage Account → Data storage → Containers**, préparation du container `partner-drop` avec le niveau **Private (no anonymous access)**.

Le portail précise que l'accès anonyme est désactivé au niveau du Storage Account : il n'est donc pas possible de rendre ce container public dans cette configuration.

![Création du container privé partner-drop](images/15-private-container-partner-drop.png)

### 2.3. Charger le rapport de test

Dans `partner-drop`, le fichier fictif **`monthly-report.txt`** est présent. Son contenu est consulté depuis l'éditeur du portail :

```text
Monthly Partner Report
Status: Complete
Items processed: 142
Storage tier: Standard
Compliance check: Passed
Next review: Scheduled
```

![Rapport monthly-report.txt présent dans le container](images/16-blob-monthly-report-uploaded.png)

**Résultat :** le fichier est disponible dans le container privé depuis le portail Azure.

---

## 3. Exercice 2 — Créer une politique d'accès et générer une SAS

### 3.1. Préparer une stored access policy

Dans **`partner-drop` → Settings → Access policy**, configuration de la politique :

| Paramètre | Valeur |
|---|---|
| **Identifier** | `partner-read-policy` |
| **Permissions** | `Read` |
| **Start** | 28/10/2026 à 00:00 |
| **Expiry** | 28/10/2026 à 07:00 |
| **Fuseau affiché** | UTC+01:00 |

![Configuration de la politique partner-read-policy](images/17-stored-access-policy-read-settings.png)

La politique limite le partage à une **fenêtre temporelle** et à la **lecture**. Les modifications ou suppressions du fichier ne font pas partie des permissions accordées par cette politique.

### 3.2. Générer un lien SAS depuis le blob

Sur **`monthly-report.txt` → Generate SAS**, la capture présente :

- **Signing method :** `Account key` ;
- **Signing key :** `Key 1` ;
- **Stored access policy :** `partner-read-policy` ;
- **Permissions :** `Read` ;
- **Allowed protocols :** `HTTPS only`.

Les dates de début et de fin sont reprises depuis la politique stockée. Le bouton **Generate SAS token and URL** est affiché ; le jeton lui-même n'est pas conservé dans la documentation.

![Paramètres SAS liés à la stored access policy](images/18-blob-sas-linked-stored-access-policy.png)

**Analyse :** il s'agit d'une **service SAS signée par une clé de compte et liée à une stored access policy**. Le partage s'effectue sans distribuer directement la clé du compte au partenaire.

---

## 4. Exercice 3 — Vérifier l'accès du partenaire

### 4.1. Accès au blob sans SAS

Une ouverture de l'URL du blob dans une fenêtre de navigation privée produit une erreur XML :

```text
PublicAccessNotPermitted
Public access is not permitted on this storage account.
```

![Accès public anonyme refusé](images/19-anonymous-public-access-blocked.png)

**Résultat négatif :** la lecture anonyme du fichier est refusée, conformément à la configuration du Storage Account.

### 4.2. Accès au blob avec SAS

Un second accès depuis le navigateur affiche cette fois le contenu de **`monthly-report.txt`**.

![Lecture réussie du rapport avec le lien SAS](images/20-sas-read-access-success.png)

**Résultat positif :** la lecture du rapport est démontrée lors du test avec le lien de partage. Les captures ne montrent pas de test d'écriture ou de suppression depuis ce lien.

---

## 5. Exercice 4 — Révoquer l'accès du partenaire

### 5.1. Supprimer la stored access policy

Retour dans **`partner-drop` → Access policy**. La liste des **Stored access policies** affiche **No results** après retrait de `partner-read-policy`.

![Absence de stored access policy après suppression](images/21-stored-access-policy-deleted.png)

### 5.2. Retester l'ancien lien SAS

Lors d'une nouvelle tentative d'accès, le navigateur retourne :

```text
AuthenticationFailed
SAS identifier cannot be found for specified signed identifier
```

![Ancien lien SAS refusé après suppression de la politique](images/22-sas-access-revoked-authentication-failed.png)

**Résultat :** l'ancien lien n'autorise plus la lecture du fichier. Le détail de l'erreur indique que l'identifiant de la politique référencée par la SAS n'est plus retrouvé.

**Analyse :** retirer la politique permet de **révoquer les SAS qui lui sont liées**, sans modifier le contenu du blob ni faire tourner la clé du Storage Account. Cela ne révoque pas toutes les autres SAS du compte.

---

## 6. Exercice 5 — Configurer la gestion du cycle de vie

### 6.1. Définir le périmètre de la règle

Dans **Storage Account → Lifecycle management**, l'éditeur affiche une règle nommée **`delete-shared-files`**. Le périmètre choisi est **Limit blobs with filters**, appliqué aux **Block blobs** et aux **Base blobs**.

![Périmètre de la règle de cycle de vie](images/23-lifecycle-rule-scope-block-blobs.png)

### 6.2. Préparer la suppression automatique

Dans l'onglet **Base blobs**, le déclencheur et l'action sont définis ainsi :

```text
If   : Base blobs haven't been modified in 30 days
Then : Delete the blob
```

![Suppression prévue après 30 jours sans modification](images/24-lifecycle-delete-after-30-days.png)

### 6.3. Restreindre au container partner-drop

Dans **Filter set**, le préfixe de blobs indiqué est **`partner-drop/`**. Ce filtre cible les objets de ce container plutôt que tous les blobs du Storage Account.

![Filtre de la règle limité au préfixe partner-drop](images/25-lifecycle-filter-partner-drop-prefix.png)

**Limite de vérification :** les captures montrent les trois onglets de l'éditeur et le bouton **Update**, mais pas une confirmation d'enregistrement, ni une exécution effective de la règle. La suppression automatique est donc **configurée dans le formulaire**, mais son application et son résultat ne sont pas démontrés.

---

## 7. Synthèse des vérifications

| Test | Résultat attendu | Résultat observé | Statut |
|---|---|---|---|
| Storage Account et container | Container privé disponible | `partner-drop` visible avec le blob | OK |
| Chargement du fichier | Rapport présent dans le container | `monthly-report.txt` consultable dans Azure Portal | OK |
| Politique SAS en lecture | Permissions `Read` et durée limitée | Paramètres visibles dans la policy et dans Generate SAS | OK |
| Accès sans SAS | Lecture anonyme refusée | `PublicAccessNotPermitted` | OK |
| Accès avec SAS | Rapport lisible | Contenu du rapport affiché dans le navigateur | OK |
| Révocation de la policy | Ancien lien refusé | `AuthenticationFailed`, identifiant SAS introuvable | OK |
| Règle lifecycle | Suppression après 30 jours, ciblée sur `partner-drop/` | Paramètres visibles dans l'éditeur | Configurée, enregistrement non confirmé |
| Suppression automatique réelle | Blob supprimé après le délai | Aucun retest de suppression visible | Non testé |

## 8. Analyse sécurité

- **Confidentialité :** l'accès anonyme au Blob Storage est désactivé et le container est privé. Le refus `PublicAccessNotPermitted` le confirme pour la requête testée.
- **Moindre privilège :** la SAS est préparée avec la permission `Read` uniquement, sur un blob précis et une durée déterminée.
- **Révocation :** l'accès fonctionnel puis l'échec de l'ancien lien après retrait de la politique démontrent l'intérêt d'une **stored access policy** pour maîtriser les partages temporaires.
- **Transport :** l'option `HTTPS only` est sélectionnée dans la génération de la SAS.
- **Exposition réseau :** le Storage Account reste accessible depuis tous les réseaux selon sa configuration initiale. Les requêtes non autorisées sont bloquées par l'authentification, mais **aucune restriction réseau ou Private Endpoint n'est testé**.
- **Cycle de vie :** une règle de suppression après 30 jours est préparée pour éviter la conservation indéfinie des fichiers partagés ; son enregistrement et son exécution restent à vérifier.

Aucune clé de compte ni aucun jeton SAS complet n'est publié dans les captures.

## 9. Nettoyage

Le module Microsoft Learn prévoit la suppression des ressources en fin de projet, mais **les captures fournies ne montrent pas la suppression du Storage Account ou du Resource Group**. Leur nettoyage effectif n'est donc pas confirmé ici.

## Conclusion

Ce Guided Project m'a permis de mettre en relation **Blob Storage privé**, **stored access policy**, **SAS en lecture seule** et **révocation du partage**.

Le test le plus significatif est le contraste entre **l'accès réussi avec le lien SAS** et le **refus du même accès après suppression de la politique**, alors que le fichier reste hébergé dans le container.

L'exercice aborde également la **gestion du cycle de vie des blobs** avec une suppression prévue après 30 jours d'inactivité. Les captures en documentent les paramètres, sans démontrer l'exécution de cette automatisation.
