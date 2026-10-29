# Exercice 02 — Guided Project: Deploy a Static Website with Azure Blob Storage

## Objectif

Publier un site statique dans **Azure Blob Storage**, vérifier l'affichage de la page d'accueil et d'une page d'erreur personnalisée, puis remplacer la page d'accueil par une nouvelle version.

**Support :** Guided Project — *Deploy a Static Website with Azure Blob Storage*.  
**Abonnement :** `Azure for Students`.  
**Région :** `Austria East`.  
**Cours associé :** [Week 04 — Sécurité Azure Storage](../../../docs/week-04/storage-security.md).

## 1. Architecture et ressources utilisées

Le site est hébergé dans le container spécial **`$web`** du compte de stockage. Azure expose les fichiers HTML par le point de terminaison du site statique ; le navigateur reçoit `index.html` à la racine et `404.html` pour une adresse inexistante.

![Architecture du site statique Azure Blob Storage](images/26-architecture-static-website-blob-storage.png)

| Ressource ou paramètre | Valeur visible dans les captures |
|---|---|
| Resource Group | `rg-gp-static-website` |
| Storage Account | `stgpstaticsitead1` |
| Région | `Austria East` |
| Performance / réplication | `Standard` / `LRS` |
| Container du site | `$web` |
| Document d'index | `index.html` |
| Document d'erreur | `404.html` |

La page **Review + create** indique un accès réseau public autorisé depuis tous les réseaux. Ce choix correspond à la publication publique du site montrée dans l'exercice.

## 2. Exercice 1 — Créer le stockage et activer le site statique

### 2.1. Préparer le Storage Account

Dans **Storage center → Blob Storage → Create a storage account**, l'écran de validation montre le groupe de ressources, le nom du compte, la région et la réplication indiqués ci-dessus. Le niveau d'accès est **Hot**.

![Récapitulatif de création du compte de stockage](images/27-storage-account-review-static-website.png)

La capture suivante montre le compte de stockage disponible dans le portail ; sa création est ainsi confirmée.

### 2.2. Activer Static website

Dans **Data management → Static website**, l'option **Enabled** est sélectionnée. Les champs affichent `index.html` comme document d'index et `404.html` comme document d'erreur. Le portail montre la création du container `$web` et l'URL du point de terminaison principal.

![Site statique activé et documents configurés](images/28-static-website-enabled-index-error-documents.png)

**Résultat :** le service de site statique est activé pour ce compte de stockage. Les captures suivantes confirment que les fichiers sont publiés dans `$web`.

---

## 3. Exercice 2 — Publier et tester la première version

### 3.1. Préparer les deux pages HTML

Le premier `index.html` est une page de présentation simple. Il affiche le titre **Version 1 - Landing Page** et le texte indiquant qu'il s'agit de la version initialement publiée.

![Contenu de la première version de index.html](images/29-index-html-initial-version.png)

Le fichier `404.html` contient un titre **404 - Page Not Found** et un lien de retour vers la page d'accueil.

![Contenu de la page d'erreur 404.html](images/30-custom-404-html.png)

### 3.2. Charger les fichiers dans `$web`

Dans le container `$web`, `index.html` apparaît dans la liste après l'envoi ; le portail affiche un message de chargement réussi. Une capture ultérieure montre également `404.html` présent dans le même container.

![Fichier index.html chargé dans le container du site](images/31-index-html-uploaded-web-container.png)

### 3.3. Tester le site et l'erreur personnalisée

L'ouverture du point de terminaison public affiche **Version 1 - Landing Page** avec le texte de la première version.

![Première version visible dans le navigateur](images/32-static-website-initial-page.png)

L'ouverture d'une adresse inexistante affiche **404 - Page Not Found** avec le lien vers la page d'accueil.

![Page 404 personnalisée visible dans le navigateur](images/33-static-website-custom-404-page.png)

**Résultat :** les captures montrent que les deux documents configurés sont servis par le point de terminaison du site statique.

---

## 4. Exercice 3 — Mettre à jour le site

### 4.1. Modifier `index.html`

Une seconde version du fichier remplace le titre par **Version 2 - Landing Page** et présente le texte comme une page mise à jour.

![Contenu de la deuxième version de index.html](images/34-index-html-updated-version.png)

### 4.2. Remplacer le blob existant

Dans l'outil d'envoi du container `$web`, le fichier `index.html` est sélectionné avec l'option **Overwrite if files already exist** cochée. La capture montre la préparation du remplacement ; elle ne constitue pas, à elle seule, la preuve de la fin de l'envoi.

![Envoi préparé pour remplacer index.html](images/35-index-html-overwrite-upload.png)

### 4.3. Vérifier la version publiée

Le navigateur affiche ensuite **Version 2 - Landing Page** et le nouveau texte. Cette vérification confirme que le contenu servi a changé.

![Deuxième version publiée et visible](images/36-static-website-updated-page.png)

## 5. Synthèse des vérifications

| Vérification | Résultat observé |
|---|---|
| Compte de stockage | Présent dans le portail après l'écran de création |
| Site statique | Activé avec `index.html`, `404.html` et le container `$web` |
| Première publication | Page **Version 1** affichée par le navigateur |
| Adresse inexistante | Page **404 - Page Not Found** affichée |
| Mise à jour | Page **Version 2** affichée après remplacement de `index.html` |

## Conclusion

Ce Guided Project montre la publication d'un site HTML dans **Azure Blob Storage** et la mise à jour de son contenu. Les captures vérifient l'affichage de la page initiale, de la page 404 et de la seconde version. Elles ne montrent pas de suppression des ressources en fin d'exercice.
