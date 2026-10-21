# Week 03 — Implement access management for Azure resources

**Support :** Microsoft Learn — *Implement access management for Azure resources*.  
**Thèmes :** affectations Azure RBAC, rôles personnalisés, Managed Identities et contrôle d'accès à Azure Key Vault.  
**Type de session :** cours théorique, sans exercice pratique réalisé.

Cette session prolonge le cours [Azure RBAC](rbac.md) et présente les différentes méthodes pour attribuer des permissions aux utilisateurs, aux applications et aux identités managées dans Azure.

---

## 1. Attribuer des rôles Azure

Une affectation **Azure RBAC** associe trois éléments :

- **Security principal** : utilisateur, groupe, service principal ou Managed Identity qui reçoit les permissions ;
- **Role definition** : rôle intégré (`Owner`, `Contributor`, `Reader`, `User Access Administrator`) ou rôle personnalisé ;
- **Scope** : Management Group, Subscription, Resource Group ou ressource individuelle.

Les permissions attribuées à un scope parent s'appliquent également aux niveaux enfants. Une affectation au niveau d'un Resource Group s'applique aux ressources qu'il contient.

Dans le portail Azure, les affectations se configurent depuis **Access control (IAM) → Add role assignment**, après avoir choisi le rôle, le membre et le scope.

Le cours présente également Azure CLI et Azure PowerShell comme méthodes d'attribution de rôles. Il s'agit ici d'exemples de commandes étudiés, **non exécutés pendant cette session**.

---

## 2. Créer des rôles personnalisés

Azure propose de nombreux **Built-in Roles**, mais il est possible de créer un **Custom Role** lorsqu'aucun rôle prédéfini ne correspond aux permissions souhaitées.

La définition d'un rôle Azure personnalisé peut être décrite en JSON avec :

| Élément | Utilité |
|---|---|
| `Actions` | Opérations de gestion autorisées |
| `NotActions` | Opérations exclues de `Actions` |
| `DataActions` | Opérations autorisées sur les données |
| `NotDataActions` | Opérations de données exclues |
| `AssignableScopes` | Périmètres où le rôle peut être attribué |

Le cours donne l'exemple d'un rôle **Billing Reader Plus**, destiné à consulter des informations de facturation et des factures. Le caractère `*` peut servir de wildcard dans les permissions.

**Attention à la distinction :** les rôles personnalisés **Azure RBAC** concernent les ressources Azure ; les rôles personnalisés **Microsoft Entra ID** concernent l'administration de l'annuaire. Ils ne se configurent pas dans le même système.

---

## 3. Managed Identities : principe et types

Une **Managed Identity** fournit à une application ou à une ressource Azure une identité dans Microsoft Entra ID, sans que le développeur ait à stocker et gérer des identifiants dans son code.

Une application utilisant une Managed Identity peut obtenir un **jeton Microsoft Entra ID** pour s'authentifier auprès d'un autre service compatible.

Deux types d'identité sont présentés :

| Type | Fonctionnement |
|---|---|
| **System-assigned** | Identité attachée à une ressource Azure. Elle est supprimée lorsque cette ressource est supprimée. |
| **User-assigned** | Identité créée comme ressource indépendante, pouvant être associée à plusieurs ressources Azure. |

Une Managed Identity peut notamment être activée depuis la section **Identity** d'un service compatible, comme une VM ou un App Service.

---

## 4. Donner accès à une ressource avec une Managed Identity

L'activation d'une identité managée ne donne pas automatiquement accès aux autres services Azure. Il faut encore lui attribuer les permissions nécessaires sur la ressource ciblée.

Exemple étudié dans le cours :

```text
Application / VM Azure
         |
         v
    Managed Identity
         |
         v
  Microsoft Entra Token
         |
         v
    Azure RBAC (IAM)
         |
         v
     Storage Account
```

Pour attribuer un rôle, on ouvre **Access control (IAM)** sur la ressource cible, puis on choisit **Add role assignment**, le rôle souhaité et la Managed Identity comme membre.

---

## 5. Examiner les permissions des utilisateurs

Dans **Microsoft Entra ID**, les autorisations par défaut dépendent notamment du type d'utilisateur :

- **Member user** : utilisateur membre du tenant, disposant de permissions par défaut plus étendues ;
- **Guest user** : utilisateur invité, dont les permissions par défaut sont plus limitées.

Le cours présente les sections **User settings** et **Roles and administrators** pour consulter les autorisations, restreindre certains comportements et examiner les rôles d'administration.

Il faut distinguer les **rôles Microsoft Entra** des **rôles Azure RBAC** : les premiers portent sur l'annuaire et les seconds sur la gestion des ressources Azure.

---

## 6. Gérer l'accès à Azure Key Vault

**Azure Key Vault** permet de stocker des **secrets**, des **clés** et des **certificats**. Le cours présente deux modèles de contrôle d'accès aux objets d'un coffre :

### Key Vault Access Policies

Les **Access Policies** servent à sélectionner les opérations qu'une identité peut effectuer sur les clés, secrets et certificats du coffre.

Les permissions peuvent être configurées séparément pour les opérations de gestion et les opérations cryptographiques. L'illustration de Microsoft Learn montre notamment l'option `Unwrap Key` dans les permissions de clé.

![Permissions configurables dans une Key Vault Access Policy](../../labs/week-03/azure-rbac/images/12-key-vault-access-policy-permissions.png)

### Azure RBAC pour Key Vault

Le modèle **Azure role-based access control** permet d'attribuer des rôles Azure spécifiques à Key Vault à partir de **Access control (IAM)**. Parmi les rôles vus dans le cours :

| Rôle | Accès principal |
|---|---|
| **Key Vault Administrator** | Administration des données du coffre, sans gestion des affectations RBAC |
| **Key Vault Reader** | Lecture des métadonnées, mais pas des valeurs des secrets |
| **Key Vault Secrets User** | Lecture du contenu des secrets |
| **Key Vault Secrets Officer** | Gestion des secrets, hors gestion des permissions |
| **Key Vault Crypto User** | Opérations cryptographiques avec les clés |
| **Key Vault Certificates Officer** | Gestion des certificats, hors permissions |

Le choix du modèle se trouve dans **Key Vault → Access configuration**. L'illustration du cours montre le modèle *Vault access policy* sélectionné, avec l'alternative *Azure role-based access control*.

![Choix du modèle de permissions Key Vault](../../labs/week-03/azure-rbac/images/13-key-vault-access-configuration-model.png)

Les accès RBAC se consultent depuis **Access control (IAM) → Check access**.

![Consultation des accès à un Key Vault depuis IAM](../../labs/week-03/azure-rbac/images/14-key-vault-iam-check-access.png)

---

## 7. Récupérer un secret dans Azure Key Vault

Une fois un secret créé dans Key Vault et les permissions accordées, sa valeur peut être consultée depuis le portail Azure :

1. Ouvrir le coffre dans Azure Portal.
2. Accéder à **Secrets**.
3. Sélectionner le secret, puis sa version.
4. Utiliser **Show secret value** pour afficher son contenu.

Le cours utilise un exemple de secret nommé `mySC300keyvaultSecret`, dont la valeur fictive est `This is my secret`.

![Consultation de la valeur d'un secret dans Key Vault](../../labs/week-03/azure-rbac/images/15-key-vault-secret-value.png)

Il présente également la récupération des secrets depuis Azure CLI, PowerShell et des applications développées en .NET, Node.js ou Python. Ces manipulations n'ont **pas été exécutées** dans cette session.

---

## Points essentiels retenus

1. **Azure RBAC** attribue un rôle à une identité sur un scope défini.
2. Les **Custom Roles** permettent de définir des permissions adaptées à un besoin précis.
3. Les **Managed Identities** permettent aux applications Azure de s'authentifier sans gérer elles-mêmes des identifiants.
4. Une Managed Identity doit recevoir les **autorisations nécessaires** sur les ressources auxquelles elle doit accéder.
5. **Azure Key Vault** dispose de deux modèles de gestion des accès aux données : les *Access Policies* et *Azure RBAC*.
6. L'accès aux **métadonnées d'un secret** et à sa **valeur** peut nécessiter des permissions différentes.

**Bilan :** ce deuxième module de la semaine 3 complète les notions de RBAC avec les identités managées et les mécanismes de contrôle d'accès de Key Vault. Il s'agit uniquement de notes de cours, sans lab pratique associé.
