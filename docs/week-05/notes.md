# Azure Security Lab — Notes

## Week 05 — AzureGoat

### Session 01 — Tentatives de déploiement avec Terraform

**Support :** [INE — AzureGoat, module 1](https://github.com/ine-labs/AzureGoat) et [fork avec Azure Functions v4](https://github.com/gasbugs/AzureGoat).

**Travaux pratiques :** [Exercice 01 — Déploiement d'AzureGoat](../../labs/azuregoat/exercise-01-deploy-azuregoat.md).

L'objectif était de déployer le module 1 dans Azure for Students et de vérifier l'ouverture du blog.

**Vérifications réalisées :** trois tentatives avec le modèle officiel en East US, Austria East et Norway East, puis validation Terraform et tentative de déploiement du fork en Norway East.

**Bilan :** aucune région autorisée sur cet abonnement ne correspondait aux régions acceptées par Azure Automation pour l'offre Student. Le dernier essai a également rencontré un quota VM de 0 vCPU et un manque de capacité Cosmos DB. Le déploiement complet est bloqué et le blog reste non validé.

La suite du projet prévoit un audit local de ces configurations Terraform et des exercices hébergés. [Programme des semaines 6 et 7](../../README.md#bloc-2--audit-et-durcissement-cloud)
