# Semaine 6 — Audit Terraform d’AzureGoat

Audit réalisé le 7 décembre 2026 pour le projet M2 Azure Security Lab. Le travail couvre les deux `main.tf` publics épinglés dans les [références Terraform](../../terraform/azuregoat/README.md).

| Configuration | Révision source | Provider AzureRM déclaré |
|---|---|---|
| Modèle officiel INE | [`b970459`](https://github.com/ine-labs/AzureGoat/blob/b97045952e6df00de735a7f27fd7c4994dcfe8c0/main.tf) | `~> 3.11.0` |
| Fork gasbugs | [`ea7bc3e`](https://github.com/gasbugs/AzureGoat/blob/ea7bc3e2c3903ad276f1a655aaac7912a27a23bf/main.tf) | `~> 4.81` |

## Méthode

Les deux fichiers ont été analysés séparément avec Checkov 3.4.14, puis relus pour relier chaque contrôle au code, à la ressource et à son périmètre. Les retests ont été réalisés sur des copies locales. Les scans portent sur le code Terraform déclaré, sans plan, sans état et sans interaction avec Azure. Les ajustements faits dans Cloud Shell pendant la semaine 5 sont hors périmètre.

Dans chaque dossier contenant un seul `main.tf` :

```bash
checkov --version
checkov -f main.tf --framework terraform --skip-download -o json > checkov.json
```

[Référence de la CLI Checkov](https://www.checkov.io/2.Basics/CLI%20Command%20Reference.html)

## Constats et corrections

| Constat | Emplacement dans INE | Emplacement dans le fork | Impact potentiel |
|---|---|---|---|
| Accès anonyme Blob Storage | [Compte et premier conteneur](https://github.com/ine-labs/AzureGoat/blob/b97045952e6df00de735a7f27fd7c4994dcfe8c0/main.tf#L70-L93), [autres conteneurs](https://github.com/ine-labs/AzureGoat/blob/b97045952e6df00de735a7f27fd7c4994dcfe8c0/main.tf#L226-L243) | [Compte et conteneurs](https://github.com/gasbugs/AzureGoat/blob/ea7bc3e2c3903ad276f1a655aaac7912a27a23bf/main.tf#L104-L131) | Lecture anonyme de blobs quand le compte autorise l’accès public et que le conteneur le permet. Le niveau `container` permet aussi de lister les blobs. |
| SSH ouvert à Internet | [Règle NSG, IP publique et association NIC](https://github.com/ine-labs/AzureGoat/blob/b97045952e6df00de735a7f27fd7c4994dcfe8c0/main.tf#L303-L377) | [Règle NSG, IP publique et association NIC](https://github.com/gasbugs/AzureGoat/blob/ea7bc3e2c3903ad276f1a655aaac7912a27a23bf/main.tf#L254-L304) | Le port TCP/22 de la VM est exposé à des tentatives de connexion depuis Internet. |
| Affectations RBAC trop larges | [Affectations et identité Automation](https://github.com/ine-labs/AzureGoat/blob/b97045952e6df00de735a7f27fd7c4994dcfe8c0/main.tf#L448-L479) | [Affectations et identité Automation](https://github.com/gasbugs/AzureGoat/blob/ea7bc3e2c3903ad276f1a655aaac7912a27a23bf/main.tf#L338-L361) | `Contributor` autorise l’identité de la VM à gérer les ressources du groupe. `Owner` donne en plus à l’identité utilisée par Automation le droit de gérer les affectations RBAC sur ce périmètre. |

### Blob Storage

Dans chaque copie, passer `allow_nested_items_to_be_public` à `false` sur le compte de stockage et mettre systématiquement `container_access_type = "private"` sur chaque bloc de conteneur. Dans le fork, cette valeur remplace aussi la condition dans le bloc `assets` et s’applique à ses trois instances. Le retest porte sur l’accès anonyme. Les accès authentifiés, les SAS et l’exposition réseau du compte doivent être vérifiés indépendamment. Avant un déploiement durci, vérifier les applications qui consomment des blobs et prévoir un accès authentifié pour les usages légitimes.

[Accès anonyme à Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/anonymous-read-access-prevent)

### SSH

Dans chaque copie, retirer le bloc `security_rule` nommé `SSH` de `azurerm_network_security_group.net_sg`. Le NSG conserve ses règles par défaut et le passage de `CKV_AZURE_10` confirme la disparition de l’autorisation ouverte. Pour administrer la VM dans une version durcie, prévoir une voie privée (Bastion ou VPN), vérifier les flux depuis les sources autorisées, puis retirer l’IP publique et désactiver l’authentification par mot de passe.

[Bonnes pratiques pour les NSG Azure](https://learn.microsoft.com/azure/networking/design-guide/network-application-security-groups)

### RBAC

Le constat est issu de la revue manuelle. Dans ce scan, Checkov n’a rapporté aucun résultat sur les deux ressources `azurerm_role_assignment` concernées. Recenser les opérations requises par la VM et Automation, supprimer les affectations superflues et attribuer des rôles ciblés au niveau de la ressource nécessaire. Par exemple, `Storage Blob Data Reader` au niveau d’un seul conteneur suffit pour un besoin de lecture Blob. Le retest RBAC reste à effectuer après définition de ces besoins. Il devra confirmer que les opérations légitimes restent autorisées et que les opérations hors périmètre sont refusées.

[Bonnes pratiques Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/best-practices)

## Résultats avant et après

| Configuration | Ressources comptées | Réussis avant → après | Échecs avant → après | Ignorés / erreurs de parsing |
|---|---:|---:|---:|---:|
| INE | 36 | 41 → 48 | 37 → 30 | 0 / 0 |
| Fork gasbugs | 32 | 40 → 47 | 37 → 30 | 0 / 0 |

| Contrôle | Occurrences par version | Avant → après |
|---|---:|---|
| `CKV_AZURE_190` — Accès anonyme aux blobs au niveau du compte | 1 | Échec → réussi |
| `CKV2_AZURE_47` — Accès anonyme Blob, contrôle de graphe | 1 | Échec → réussi |
| `CKV_AZURE_34` — Niveau d’accès privé du conteneur | 4 | Échec → réussi |
| `CKV_AZURE_10` — SSH restreint depuis Internet | 1 | Échec → réussi |

Sept occurrences passent en réussite dans chaque version, sans nouvel échec. Les quatre scans renvoient le code de sortie `1` car des contrôles échouent encore. Les échecs restants comprennent notamment l’exposition réseau du compte de stockage (`CKV_AZURE_59`), la présence d’une IP publique sur la NIC (`CKV_AZURE_119`) et l’authentification par mot de passe de la VM (`CKV_AZURE_1`). Les résultats confirment les changements dans le code. Leur effet sur un déploiement et la compatibilité des applications restent à vérifier sur Azure.
