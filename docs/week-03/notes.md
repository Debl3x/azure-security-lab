# Azure Security Lab — Notes

## Week 03 — IAM, Azure RBAC & Managed Identities

### Session 01 — Secure your Azure resources with Azure RBAC

**Support :** Microsoft Learn — *Secure your Azure resources with Azure RBAC*.  
**Cours détaillé :** [Azure RBAC](rbac.md).  
**Travaux pratiques :** [Exercice — Secure Azure Resources with RBAC](../../labs/week-03/azure-rbac/exercise-01-secure-azure-resources-with-rbac.md).

Cette session est consacrée à la gestion des autorisations sur les ressources Azure depuis le portail.

**Notions étudiées :**

- distinction entre Microsoft Entra ID et Azure RBAC ;
- principaux rôles intégrés (`Owner`, `Contributor`, `Reader`, `User Access Administrator`) ;
- définition d'une affectation RBAC : **principal, rôle et scope** ;
- hiérarchie Management Group → Subscription → Resource Group → Resource ;
- héritage des affectations ;
- consultation des permissions et des rôles dans **Access control (IAM)** ;
- suivi des créations et suppressions d'affectations dans **Activity Log**.

**Exercices réalisés dans Azure Portal :**

1. Consultation de mes permissions sur **Azure for Students** et des affectations de rôles du Resource Group `example-group`.
2. Attribution du rôle **Virtual Machine Contributor** sur `example-group`, puis vérification de son apparition dans les affectations.
3. Consultation de l'**Activity Log** et filtrage des opérations de création et de suppression de rôles.

**Bilan :** le cours et les exercices m'ont permis de voir comment consulter, affecter et retrouver dans les journaux des permissions Azure RBAC.

---

### Session 02 — Implement access management for Azure resources

**Support :** Microsoft Learn — *Implement access management for Azure resources*.  
**Cours détaillé :** [Implement access management for Azure resources](access-management.md).  
**Travaux pratiques :** aucun exercice pour ce module.

Cette deuxième session approfondit l'attribution des permissions Azure et présente la gestion des identités applicatives et des accès à Azure Key Vault.

**Notions étudiées :**

- attribution de rôles et création de rôles Azure personnalisés ;
- Managed Identities **system-assigned** et **user-assigned** ;
- affectation de permissions RBAC aux identités managées pour accéder à d'autres ressources ;
- permissions par défaut des utilisateurs **Member** et **Guest** dans Entra ID ;
- modèles d'accès à Key Vault : **Access Policies** et **Azure RBAC** ;
- permissions sur les clés, les secrets et les certificats ;
- consultation d'un secret Key Vault depuis le portail ou via des outils de script (présentés dans le cours).

**Bilan :** cette session apporte les bases nécessaires pour comprendre les accès entre services Azure et le contrôle des permissions sur Key Vault, sans configuration pratique réalisée.
