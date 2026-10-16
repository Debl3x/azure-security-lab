# Week 02 — Microsoft Entra ID : identité, groupes et contrôle des accès

## Session 03 — Microsoft Entra ID & Azure RBAC

**Support :** [Microsoft Learn — Guided Project: New Employee Access with Microsoft Entra ID and RBAC](https://learn.microsoft.com/en-us/training/modules/guided-project-new-employee-access/).  
**Périmètre :** comptes utilisateurs, groupes de sécurité, rôles Azure, scopes, authentification et Temporary Access Pass (TAP).  
**Mise en pratique :** [Exercice 04 — New Employee Access](../../labs/week-02/entra-id-guided-project/exercise-04-new-employee-access-entra-rbac.md).

## 1. Microsoft Entra ID : qu'est-ce que c'est ?

**Microsoft Entra ID** est le service d'identité et de gestion des accès de Microsoft. Il permet de gérer les comptes, l'appartenance aux groupes et les méthodes d'authentification des utilisateurs, ainsi que les identités utilisées par des applications.

Il est important de distinguer **identification**, **authentification** et **autorisation** :

- **Identification :** l'utilisateur présente une identité (ex. un *User Principal Name* ou UPN).
- **Authentification :** le service vérifie que l'utilisateur contrôle cette identité (mot de passe, passkey, méthode forte, etc.).
- **Autorisation :** les permissions accordées déterminent les actions que l'identité peut effectuer sur une ressource.

```text
Utilisateur → Microsoft Entra ID → Authentification
                         |
                         v
                    Identité reconnue
                         |
                         v
             Azure RBAC + scope d'affectation
                         |
                         v
              Actions autorisées ou refusées
```

**À retenir :** Entra ID gère les identités. **Azure RBAC** gère les autorisations sur les ressources Azure. Les rôles d'administration d'Entra ID et les rôles Azure RBAC constituent **deux systèmes de rôles distincts**.

---

## 2. Utilisateurs et groupes de sécurité

Un **utilisateur** est un objet du tenant Microsoft Entra. Dans ce lab, un compte interne de type `Member` simule un nouvel employé.

Le **User Principal Name (UPN)** correspond au nom de connexion de cet utilisateur. Le nom affiché (*Display name*) peut être différent.

Un **Security Group** rassemble des identités afin de leur attribuer les mêmes autorisations. Par exemple :

```text
Alex Guided Project (utilisateur)
               |
               v
      gp-rg-readers (groupe)
               |
               v
     Attribution Azure RBAC Reader
               |
               v
      rg-gp-access-model (scope)
```

En attribuant les droits au groupe plutôt qu'à chaque compte individuellement, il est plus simple de faire évoluer les accès lorsqu'un employé rejoint ou quitte une équipe. Dans ce projet, le mode d'appartenance est **Assigned** : les membres sont ajoutés explicitement.

**Bonnes pratiques :** nommer les groupes selon leur fonction, utiliser les groupes plutôt que multiplier les affectations individuelles et retirer les accès devenus inutiles.

---

## 3. Azure RBAC : rôle, membre et scope

Une affectation **Azure Role-Based Access Control (RBAC)** se compose de trois éléments :

| Élément | Rôle |
|---|---|
| **Security principal** | Qui reçoit la permission ? Utilisateur, groupe, service principal ou identité managée. |
| **Role definition** | Quelles actions sont autorisées ? Ex. `Reader`, `Contributor`, `Owner`. |
| **Scope** | Où s'appliquent ces actions ? Ex. abonnement, Resource Group ou ressource. |

Les principaux scopes s'organisent hiérarchiquement :

```text
Management Group
        |
    Subscription
        |
   Resource Group
        |
      Resource
```

Une affectation à un niveau supérieur est généralement **héritée** par les niveaux inférieurs. Donner un rôle sur un seul Resource Group réduit donc le périmètre par rapport à une affectation sur toute la Subscription.

### Quelques rôles courants

| Rôle | Idée principale |
|---|---|
| **Reader** | Lire les informations de gestion des ressources, sans les modifier. |
| **Contributor** | Gérer les ressources, sans pouvoir attribuer librement des rôles Azure RBAC. |
| **Owner** | Gestion des ressources et des affectations de rôles au scope concerné. |
| **User Access Administrator** | Gestion des accès des utilisateurs aux ressources Azure. |

**Nuance importante :** le rôle Azure `Reader` concerne les opérations de gestion (*management plane*). Il **ne confère pas automatiquement le droit de lire le contenu des blobs** d'un Storage Account. L'accès aux données peut exiger des rôles de données dédiés, par exemple `Storage Blob Data Reader`.

---

## 4. Principe du moindre privilège

Le **Least Privilege** consiste à n'accorder que les permissions nécessaires à la fonction de l'utilisateur et uniquement dans le bon périmètre.

Pour un employé qui doit consulter l'inventaire d'un Resource Group, on peut lui attribuer `Reader` sur ce groupe plutôt que `Contributor` ou `Owner` sur l'abonnement.

**Méthode de vérification :**

1. Créer un compte utilisateur de test, distinct de l'administrateur.
2. Ajouter ce compte au groupe de sécurité approprié.
3. Affecter `Reader` au groupe sur le Resource Group cible.
4. Se connecter avec le compte utilisateur et **vérifier que la consultation fonctionne**.
5. Tenter une opération d'écriture pour vérifier qu'elle est **refusée**.

La vérification en positif (*lecture autorisée*) et en négatif (*écriture refusée*) est plus pertinente qu'une simple capture montrant une affectation de rôle.

---

## 5. Authentification et méthodes fortes

Microsoft Entra ID propose plusieurs méthodes, dont les **passkeys FIDO2**, Microsoft Authenticator, les jetons OATH, les **Temporary Access Pass** et, selon les politiques, le SMS ou les appels.

La **MFA (Multi-Factor Authentication)** combine des facteurs d'authentification indépendants. Les **Conditional Access Policies** peuvent imposer des conditions d'accès selon le contexte (utilisateur, application, risque, appareil, localisation, etc.), lorsque les licences et prérequis nécessaires sont réunis.

Ce lab **n'implémente pas une politique Conditional Access** et ne démontre pas une campagne de déploiement MFA complète : il se concentre sur le **TAP**.

### Temporary Access Pass (TAP)

Le TAP est un code temporaire délivré par un administrateur pour faciliter l'arrivée d'un utilisateur ou l'enregistrement de méthodes d'authentification fortes. Il peut être limité dans le temps et éventuellement à un seul usage.

Dans le projet guidé :

- la méthode TAP est activée pour le groupe `gp-rg-readers` ;
- un TAP est préparé pour `Alex Guided Project` ;
- sa durée de validité est de **1 heure** ;
- le paramètre **One-time use** est activé.

La durée réduite limite l'exposition d'un code. Un TAP doit néanmoins être traité comme un **secret d'authentification tant qu'il reste valable** ; il ne remplace ni la gestion du cycle de vie des comptes ni les stratégies d'accès.

---

## 6. Management plane, data plane et refus d'accès

Le **management plane** regroupe les opérations de configuration et d'administration de ressources via Azure Resource Manager : créer un Resource Group, déployer un Storage Account, modifier une ressource, etc.

Le **data plane** correspond aux actions sur les données gérées par certains services : consulter un blob, ajouter un objet dans un container, lire un secret Key Vault, etc.

Lors d'une opération non autorisée, Azure peut retourner `AuthorizationFailed`. Ce résultat est particulièrement parlant lorsqu'une identité disposant du rôle `Reader` tente de créer une ressource.

**Dans le lab :** le compte de test peut consulter le Resource Group `rg-gp-access-model` et voir le Storage Account, mais ses tentatives de création de Resource Group et de validation d'un nouveau déploiement de Storage Account sont refusées. Cela valide le comportement attendu du rôle en lecture seule pour les opérations observées.

---

## 7. Points essentiels retenus

1. **Entra ID** gère utilisateurs, groupes et méthodes d'authentification ; **Azure RBAC** contrôle les actions sur les ressources Azure.
2. Une affectation RBAC combine **une identité**, **un rôle** et **un scope**.
3. Les **groupes** facilitent la gestion des accès à plusieurs utilisateurs.
4. Le **moindre privilège** se teste dans les deux sens : une opération autorisée et une opération refusée.
5. **Reader** ne donne pas de droit d'écriture sur les ressources, ni systématiquement de droit de lecture sur toutes leurs données.
6. Le **Temporary Access Pass** peut faciliter l'onboarding avec une durée et un nombre d'usages limités.

**Lab associé :** [Exercice 04 — New Employee Access with Entra ID and RBAC](../../labs/week-02/entra-id-guided-project/exercise-04-new-employee-access-entra-rbac.md).
