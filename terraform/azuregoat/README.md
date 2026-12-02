# AzureGoat — Configurations Terraform

Ces références figent les sources publiques des deux versions utilisées pendant la semaine 5. Les ajustements locaux faits dans Cloud Shell sont décrits dans le [compte rendu](../../labs/azuregoat/exercise-01-deploy-azuregoat.md). Les fichiers exacts de ces sessions n'étaient pas disponibles pour archivage.

| Version | Configuration Terraform |
|---|---|
| Modèle officiel INE | [`main.tf` au commit `b970459`](https://github.com/ine-labs/AzureGoat/blob/b97045952e6df00de735a7f27fd7c4994dcfe8c0/main.tf) |
| Fork gasbugs | [`main.tf` au commit `ea7bc3e`](https://github.com/gasbugs/AzureGoat/blob/ea7bc3e2c3903ad276f1a655aaac7912a27a23bf/main.tf) |

## Extrait du fork — Versions Terraform et providers

```hcl
terraform {
  required_version = ">= 1.7, < 2.0"
  required_providers {
    azurerm = { source = "hashicorp/azurerm", version = "~> 4.81" }
    random  = { source = "hashicorp/random", version = "~> 3.7" }
    archive = { source = "hashicorp/archive", version = "~> 2.8" }
  }
}
```

## Audit local

Placer le fichier `main.tf` de chaque source dans un dossier de travail distinct et analyser chaque fichier avec la même version de Checkov. Exemple de commande à lancer dans le dossier du fichier à analyser.

```bash
checkov -f main.tf --framework terraform --skip-download
```

Prévalidation avec Checkov 3.4.14 : les deux fichiers ont été analysés sans erreur de parsing. Sur une copie du modèle officiel, désactiver l'accès public aux objets du compte Storage a fait passer le contrôle `CKV_AZURE_190` de `FAILED` à `PASSED`. Ce résultat porte sur le code analysé.
