## Week 01 — Session 03 : Azure CLI et Cloud Shell

### Vérification de l'environnement

```bash
az account show --output table
az account list --output table
az group list --output table
az --help
```

### Création des ressources

```bash
# Création du Resource Group
az group create \
  --name rg-gp-cli-demo \
  --location switzerlandnorth

# Création d'un compte de stockage
az storage account create \
  --name <storage-account-name> \
  --resource-group rg-gp-cli-demo \
  --location switzerlandnorth \
  --sku Standard_LRS

# Affichage des ressources
az resource list \
  --resource-group rg-gp-cli-demo \
  --output table
```

### Tags et filtrage

```bash
# Ajouter des tags au Resource Group
az tag update \
  --resource-id $(az group show \
    --name rg-gp-cli-demo \
    --query id -o tsv) \
  --operation Merge \
  --tags environment=test department=development

# Lister les ressources avec JMESPath
az resource list \
  --resource-group rg-gp-cli-demo \
  --query "[].{Name:name,Type:type,Location:location}" \
  --output table
```

### Diagnostic des erreurs rencontrées

```bash
# Vérification du fournisseur Microsoft.Storage
az provider show \
  --namespace Microsoft.Storage \
  --query registrationState -o tsv

# Enregistrement du fournisseur
az provider register \
  --namespace Microsoft.Storage \
  --wait

# Consultation des restrictions régionales
az policy assignment list \
  --disable-scope-strict-match \
  --query "[].{Name:displayName,Parameters:parameters}" \
  -o json
```

### Nettoyage

```bash
# Supprimer le Resource Group et ses ressources
az group delete \
  --name rg-gp-cli-demo \
  --yes

# Vérifier sa suppression
az group exists --name rg-gp-cli-demo
```

Résultat attendu pour la dernière commande : `false`.
