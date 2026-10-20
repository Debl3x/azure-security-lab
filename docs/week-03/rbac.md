# Week 03 — Azure RBAC

## Secure your Azure resources with Azure RBAC

**Support :** [Microsoft Learn — Secure your Azure resources with Azure RBAC](https://learn.microsoft.com/en-us/training/modules/secure-azure-resources-with-rbac/)  
**Sujet :** contrôle des accès aux ressources Azure avec les rôles RBAC.  
**Exercice associé :** [Secure Azure Resources with RBAC](../../labs/week-03/azure-rbac/exercise-01-secure-azure-resources-with-rbac.md).

## 1. Microsoft Entra ID et Azure RBAC

**Microsoft Entra ID** est utilisé pour gérer les identités et l'authentification, tandis que **Azure Role-Based Access Control (RBAC)** permet de gérer les autorisations sur les ressources Azure.

Chaque abonnement Azure est associé à un annuaire Microsoft Entra. Les utilisateurs, groupes et applications peuvent se voir attribuer des rôles pour accéder aux ressources de l'abonnement.

Azure RBAC repose sur **Azure Resource Manager (ARM)**. Son objectif est de préciser ce qu'une identité est autorisée à faire, et sur quelle partie de l'environnement Azure.

Le cours distingue trois familles de rôles :

- **Microsoft Entra roles** : rôles d'administration de l'annuaire, comme Global Administrator.
- **Azure roles** : rôles de gestion des ressources, comme Owner, Contributor et Reader.
- **Classic subscription administrator roles** : anciens rôles d'administration des abonnements.

![Différentes familles de rôles dans Azure](../../labs/week-03/azure-rbac/images/01-rbac-roles-hierarchy.png)

## 2. La hiérarchie des scopes

Un **scope** correspond au périmètre sur lequel s'applique une autorisation RBAC.

```text
Management Group
       |
  Subscription
       |
 Resource Group
       |
    Resource
```

Les rôles attribués à un niveau parent sont hérités par les niveaux enfants. Par exemple, un rôle attribué au niveau de l'abonnement s'applique aux Resource Groups qu'il contient.

Au contraire, un rôle attribué uniquement à un Resource Group ne concerne pas automatiquement les autres Resource Groups de l'abonnement.

## 3. Access control (IAM) dans Azure Portal

Dans le portail Azure, la section **Access control (IAM)** permet de consulter et de gérer les permissions à un scope donné.

Les principaux onglets sont :

- **Check access** : consulter les accès d'une identité.
- **Role assignments** : afficher les affectations de rôles existantes.
- **Roles** : consulter les définitions de rôles disponibles.
- **Deny assignments** : consulter les éventuelles affectations de refus.

![Exemple de la section Access control (IAM) du cours](../../labs/week-03/azure-rbac/images/02-rbac-iam-role-assignments-example.png)

L'illustration ci-dessus provient de Microsoft Learn : elle montre un utilisateur fictif possédant le rôle **Backup Operator** sur un Resource Group.

## 4. Les trois éléments d'une affectation RBAC

Pour attribuer un rôle, Azure associe trois éléments :

| Élément | Description | Question |
|---|---|---|
| **Security principal** | Utilisateur, groupe ou identité d'application recevant l'accès | **Who?** |
| **Role definition** | Ensemble des permissions attribuées | **What?** |
| **Scope** | Resource Group, abonnement ou autre périmètre où s'appliquent les permissions | **Where?** |

![Composition d'une role assignment](../../labs/week-03/azure-rbac/images/03-rbac-role-assignment-three-elements.png)

L'association de ces trois éléments est une **Role Assignment**. La suppression d'une affectation retire l'accès correspondant, sans supprimer l'utilisateur ou la définition de rôle.

## 5. Les principaux rôles intégrés

Azure propose des **Built-in Roles** ; des **Custom Roles** peuvent aussi être créés si les rôles intégrés ne conviennent pas.

| Rôle | Permissions principales |
|---|---|
| **Owner** | Gestion des ressources, y compris la possibilité de déléguer les accès |
| **Contributor** | Création et gestion des ressources, sans attribution des accès à d'autres identités |
| **Reader** | Consultation des ressources sans modification |
| **User Access Administrator** | Gestion des accès aux ressources Azure |

Il existe aussi des rôles spécialisés, par exemple **Virtual Machine Contributor**, destiné à la gestion des machines virtuelles.

## 6. Le modèle d'autorisation Azure RBAC

Azure RBAC fonctionne essentiellement selon un modèle d'**autorisation (*allow*)**. Les permissions accordées par plusieurs affectations applicables peuvent se cumuler.

Une définition de rôle contient notamment :

- **`Actions`** : opérations autorisées sur les ressources via Azure Resource Manager.
- **`NotActions`** : opérations retirées de l'ensemble `Actions` de ce rôle.

Le rôle **Contributor** autorise un grand nombre d'opérations, mais exclut certaines actions liées à la gestion des rôles et de leurs affectations.

**À retenir :** `NotActions` ne correspond pas à une interdiction générale : c'est une exclusion dans la définition du rôle concerné.

## 7. Suivi des changements

Le **Activity Log** du portail Azure permet de consulter les opérations effectuées sur les ressources et les affectations de rôles. Les créations et suppressions d'affectations RBAC sont notamment visibles via :

```text
Microsoft.Authorization/roleAssignments/write
Microsoft.Authorization/roleAssignments/delete
```

Ces opérations peuvent être recherchées dans **Monitor → Activity log** avec des filtres.

---

## Points essentiels retenus

1. **Entra ID** identifie et authentifie ; **Azure RBAC** autorise des actions sur des ressources.
2. Une affectation de rôle repose sur **Security principal + Role definition + Scope**.
3. Les scopes sont hiérarchiques et les autorisations peuvent être héritées.
4. **Access control (IAM)** sert à consulter et attribuer les rôles dans Azure Portal.
5. **Activity Log** permet de retrouver les changements d'affectations RBAC.

**Application pratique :** [Exercice — Secure Azure Resources with RBAC](../../labs/week-03/azure-rbac/exercise-01-secure-azure-resources-with-rbac.md).
