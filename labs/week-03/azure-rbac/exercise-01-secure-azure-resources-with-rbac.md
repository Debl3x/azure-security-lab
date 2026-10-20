# Exercice 01 — Secure your Azure resources with Azure RBAC

## Objectif

Découvrir la gestion des accès Azure RBAC dans le **portail Azure**, à travers trois exercices du module Microsoft Learn :

1. Lister les accès et les rôles existants.
2. Ajouter une affectation de rôle.
3. Consulter les changements dans les journaux d'activité.

**Support :** [Microsoft Learn — Secure your Azure resources with Azure RBAC](https://learn.microsoft.com/en-us/training/modules/secure-azure-resources-with-rbac/).  
**Abonnement :** `Azure for Students`.  
**Resource Group utilisé :** `example-group`.  
**Cours associé :** [Week 03 — Azure RBAC](../../../docs/week-03/rbac.md).

## 1. Exercice 1 — List access using Azure RBAC and Azure Portal

### 1.1. Vérifier mes permissions

Dans le portail Azure, ouverture de **My permissions**, puis sélection de l'abonnement `Azure for Students`.

La page indique que mon compte dispose du rôle intégré **Owner** sur l'abonnement.

![Vérification de mes permissions Azure](images/04-rbac-my-permissions-owner-subscription.png)

### 1.2. Afficher les affectations de rôles

Depuis **Resource Groups → `example-group` → Access control (IAM) → Role assignments**, consultation des rôles attribués.

La liste affiche deux entrées **Owner** avec le scope **Subscription (Inherited)**.

![Affectations Owner visibles dans IAM](images/05-rbac-existing-owner-assignments.png)

### 1.3. Consulter les rôles disponibles

Dans l'onglet **Roles**, consultation de plusieurs rôles intégrés, notamment **Owner**, **Contributor** et **Reader**.

![Liste des rôles intégrés Azure](images/06-rbac-built-in-roles-list.png)

**Résultat :** j'ai pu consulter mes permissions, les affectations présentes sur le Resource Group et les définitions de rôles disponibles.

---

## 2. Exercice 2 — Grant access using Azure RBAC and Azure Portal

### 2.1. Sélectionner un rôle

Dans **`example-group` → Access control (IAM) → Add → Add role assignment**, recherche des rôles liés aux machines virtuelles.

Sélection du rôle intégré **Virtual Machine Contributor**.

![Sélection de Virtual Machine Contributor](images/07-rbac-vm-contributor-role-selection.png)

### 2.2. Préparer l'affectation

Après sélection de mon compte dans l'onglet **Members**, consultation de l'écran **Review + assign**.

Les paramètres affichés sont :

| Paramètre | Valeur |
|---|---|
| **Role** | `Virtual Machine Contributor` |
| **Member** | Mon compte utilisateur |
| **Scope** | Resource Group `example-group` |

![Récapitulatif avant attribution du rôle](images/08-rbac-vm-contributor-review-assignment.png)

### 2.3. Vérifier l'affectation

Retour dans **Role assignments** pour consulter les autorisations présentes.

Une nouvelle ligne **Virtual Machine Contributor** apparaît à côté des affectations **Owner** déjà présentes. Le scope indiqué est **This resource**, correspondant ici au Resource Group `example-group`.

![Rôle Virtual Machine Contributor ajouté](images/09-rbac-vm-contributor-assignment-verified.png)

**Résultat :** l'affectation du rôle `Virtual Machine Contributor` a été ajoutée et est visible dans **Access control (IAM)**.

---

## 3. Exercice 3 — View activity logs for Azure RBAC changes

### 3.1. Consulter Activity Log

Dans **Monitor → Activity log**, sélection de l'abonnement `Azure for Students` et consultation des événements liés aux affectations de rôles.

La vue présentée montre **quatre opérations**, toutes avec le statut **Succeeded** :

- deux **Create role assignment** ;
- deux **Delete role assignment**.

![Journal des créations et suppressions de rôles](images/10-rbac-monitor-activity-log-changes.png)

### 3.2. Filtrer les opérations

Utilisation du filtre **Operation** pour afficher les catégories suivantes :

- `Create role assignment` ;
- `Delete role assignment` ;
- `Create or update custom role definition` ;
- `Delete custom role definition`.

![Sélection des filtres d'opérations RBAC](images/11-rbac-monitor-operation-filters.png)

**Résultat :** le journal d'activité permet de retrouver les opérations de création et de suppression d'affectations RBAC, ainsi que leur statut.

---

## Conclusion

Ces exercices m'ont permis de manipuler les trois fonctionnalités principales vues dans le module :

- **Consulter** les rôles et les permissions dans Azure Portal ;
- **Attribuer** un rôle à une identité sur un Resource Group ;
- **Retrouver** les changements d'affectations dans Activity Log.

Toutes les manipulations présentées ont été réalisées depuis le **portail Azure**, sans commandes Azure CLI.
