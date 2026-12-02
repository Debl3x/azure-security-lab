# Exercice 01 — Déploiement d'AzureGoat avec Terraform

## Objectif

Déployer le module 1 et vérifier que le blog s'ouvre sur Azure for Students.

## Manipulations

Le modèle officiel d'INE a été testé en East US, Austria East et Norway East. Le fork communautaire `gasbugs/AzureGoat`, qui utilise Azure Functions v4 et AzureRM 4, a ensuite été validé avec `terraform validate` et testé en Norway East.

## Difficultés rencontrées

| Essai | Résultat observé |
|---|---|
| Modèle officiel, East US | La politique régionale de l'abonnement a rejeté plusieurs créations avec `RequestDisallowedByAzure`. |
| Modèle officiel, Austria East | Azure Automation et le plan Functions demandé étaient indisponibles. Azure a aussi signalé des problèmes de capacité pour Cosmos DB et la VM. |
| Modèle officiel, Norway East | Azure Automation a refusé la création du compte pour l'offre Student. Cosmos DB et la VM ont rencontré des limites de capacité. La configuration Blob a échoué avec `ParentResourceNotFound`. |
| Fork, Norway East | La configuration Terraform a passé la validation. Le déploiement a ensuite échoué sur Azure Automation, Cosmos DB et le quota de la famille VM Dsv6, fixé à 0 vCPU dans cette région. |

La politique de l'abonnement autorisait Denmark East, Norway East, Switzerland North, Austria East et Italy North. Azure Automation a indiqué une liste distincte pour les offres Student et Free Trial. Les deux listes n'avaient aucune région commune.

## Bilan

Le module n'a pas été déployé en entier et le fonctionnement du blog n'a pas été validé. La création de certaines ressources a pu aboutir avant l'échec. Le nettoyage reste à confirmer dans Azure.
