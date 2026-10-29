# Azure Security Lab — Notes

## Week 04 — Storage, Key Vault & Security Lab

### Session 01 — Implement security for Azure Storage

**Support :** Microsoft Learn — [*Implement security for Azure Storage for the cloud and AI security engineer*](https://learn.microsoft.com/en-us/training/paths/implement-azure-storage-security/).  
**Cours détaillés :** [Sécurité et accès](storage-security.md), [sécurité réseau](storage-network-security.md) et [Microsoft Defender for Storage](defender-for-storage.md).  
**Travaux pratiques :** aucune manipulation Azure documentée pour cette session.

Cette session porte sur la sécurisation des comptes de stockage, le contrôle des accès aux données, les restrictions réseau et la détection des menaces. Les notes fournies couvrent ces trois modules du parcours ; les scénarios **Contoso** sont des exemples du cours, pas des ressources déployées dans mon abonnement.

**Notions étudiées :**

- paramètres de sécurité du Storage Account : transfert HTTPS, version minimale de TLS, accès anonyme aux blobs et réplication entre tenants ;
- modèles d'autorisation : **Shared Key**, **SAS** et **Microsoft Entra ID avec Azure RBAC** ;
- identité managée pour accéder au stockage sans clé de compte dans l'application ;
- **stored access policies** pour gérer la durée et les permissions de SAS de service ;
- identification des usages de Shared Key avant sa désactivation, puis contrôle avec Azure Policy ;
- pare-feu du compte de stockage, règles **VNet**, **IP**, **resource instance**, exceptions pour services de confiance et **private endpoints** ;
- Microsoft Defender for Storage : surveillance de l'activité, analyse antimalware, contexte des données sensibles, couverture et acheminement des alertes.

**Bilan :** ce cours relie les contrôles d'accès, le périmètre réseau et la détection. Les procédures et validations décrites dans Microsoft Learn restent des éléments théoriques de la session : aucun Storage Account, rôle RBAC, endpoint privé ou plan Defender n'est présenté ici comme configuré ou testé personnellement.

---

### Session 02 — Guided Project : Share files securely

**Support :** Microsoft Learn — [*Guided Project: Share files securely*](https://learn.microsoft.com/en-us/training/modules/guided-project-share-files-securely/).  
**Travaux pratiques :** [Exercice 01 — Share files securely](../../labs/week-04/azure-storage/exercise-01-share-files-securely.md).

Ce Guided Project met en pratique la création d'un **container Blob privé**, l'utilisation d'une **stored access policy** et d'une **SAS en lecture seule** pour partager temporairement un rapport fictif avec un partenaire.

**Vérifications réalisées :** accès anonyme refusé (`PublicAccessNotPermitted`), lecture autorisée avec la SAS, puis ancien lien refusé (`AuthenticationFailed`) après suppression de la politique.

Une règle **Lifecycle management** ciblant `partner-drop/` est préparée pour supprimer les blobs après 30 jours sans modification. Son enregistrement et son exécution ne sont pas visibles dans les captures.

---

### Session 03 — Guided Project: Deploy a Static Website with Azure Blob Storage

**Support :** Guided Project — *Deploy a Static Website with Azure Blob Storage*.  
**Travaux pratiques :** [Exercice 02 — Deploy a Static Website with Azure Blob Storage](../../labs/week-04/azure-storage/exercise-02-deploy-static-website.md).

Ce projet pratique utilise le compte de stockage `stgpstaticsitead1` et le container spécial `$web` pour publier des pages HTML. Le site statique est activé avec `index.html` comme document d'accueil et `404.html` comme document d'erreur.

**Vérifications réalisées :** affichage de la page **Version 1**, affichage de la page 404 personnalisée pour une adresse inexistante, puis affichage de la page **Version 2** après remplacement de `index.html`. Les captures ne documentent pas le nettoyage des ressources.

---

### Session 04 — Secure Azure Key Vault

**Support :** cours théorique transmis dans `4.4.zip`.  
**Cours détaillé :** [Sécurité d'Azure Key Vault](key-vault-security.md).  
**Travaux pratiques :** aucune manipulation Azure documentée pour cette session.

Le cours traite du choix entre **Standard** et **Premium**, de **soft delete** et **purge protection**, du contrôle de conformité avec **Azure Policy**, puis de la séparation entre **control plane** et **data plane**. Il compare les modèles d'autorisation, les rôles **Azure RBAC**, l'élévation temporaire via **PIM** et plusieurs modèles d'accès réseau : pare-feu IP, service endpoints, private endpoints et périmètre de sécurité réseau.

**Bilan :** ces procédures sont des éléments du support de cours. Les illustrations fournies ne montrent pas de coffre déployé ou de configuration Key Vault réalisée personnellement.

