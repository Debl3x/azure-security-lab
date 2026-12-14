# Azure Security Lab

**Alexis Debra · Master 2 Cybersécurité · Université de Caen Normandie · 2026–2027**

J’ai étudié les accès réseau, les permissions et le partage de fichiers sur Azure for Students. J’ai ensuite comparé deux versions de l’infrastructure Terraform d’AzureGoat.

## Travaux et résultats

| Semaine | Compte rendu | Résultat |
|:--|:--|:--|
| 1 | [Machine Ubuntu](labs/week-01/lab-perso/process.md) | Connexion SSH réussie après correction des permissions de la clé sous Windows. |
| 2 | [DNS et peering](labs/week-02/networking-fundamentals/exercise-02-dns-peering.md) · [Filtrage](labs/week-02/networking-fundamentals/exercise-03-secure-workloads.md) | Quatre réponses ICMP sur quatre dans chaque sens après le peering. La cause de l’erreur TLS reste indéterminée. |
| 2 | [Microsoft Entra ID](labs/week-02/entra-id-guided-project/exercise-04-new-employee-access-entra-rbac.md) | Le compte Reader consulte les ressources mais ne peut pas valider un nouveau déploiement. |
| 3 | [Azure RBAC](labs/week-03/azure-rbac/exercise-01-secure-azure-resources-with-rbac.md) | Attribution d’un rôle sur un groupe de ressources et consultation du journal d’activité. |
| 4 | [Partage SAS](labs/week-04/azure-storage/exercise-01-share-files-securely.md) · [Site statique](labs/week-04/azure-storage/exercise-02-deploy-static-website.md) | Le lien de lecture cesse de fonctionner après révocation. Le site affiche la seconde version de la page d’accueil. |
| 5 | [Déploiement d’AzureGoat](labs/azuregoat/exercise-01-deploy-azuregoat.md) | Quatre essais. Aucune région commune entre celles autorisées par l’abonnement et celles acceptées par Automation. |
| 6 | [Audit Terraform](docs/week-06/terraform-audit.md) | Les contrôles Checkov en échec passent de 37 à 30 par version. La réduction des droits RBAC reste à tester. |

## Accès aux documents

- [Notes et commandes](docs/README.md)
- [Travaux pratiques et captures](labs/README.md)
- [Versions Terraform étudiées](terraform/azuregoat/README.md)
- [Programme initial et calendrier](PROGRAMME.md)

Les résultats d’octobre proviennent des essais sur Azure. Les corrections de décembre ont été contrôlées localement sur le code Terraform. Le blog AzureGoat n’a pas pu être validé en ligne.
