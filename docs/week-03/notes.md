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

**Suite de la semaine 03 :** Managed Identities — à documenter lors de la prochaine session.
