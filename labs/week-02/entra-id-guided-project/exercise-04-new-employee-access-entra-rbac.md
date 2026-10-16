# Exercice 04 — Guided Project : New Employee Access with Microsoft Entra ID and RBAC

## Objectif

Mettre en place l'accès d'un **nouvel employé fictif** à un environnement Azure, en s'appuyant sur **Microsoft Entra ID**, un **groupe de sécurité** et le rôle Azure RBAC **Reader**. Puis vérifier que ce compte peut consulter les ressources du groupe ciblé **sans pouvoir en créer**.

**Support :** [Microsoft Learn — Guided Project: New Employee Access](https://learn.microsoft.com/en-us/training/modules/guided-project-new-employee-access/).  
**Abonnement :** Azure for Students.  
**Région du Storage Account et du Resource Group observée :** Austria East.  
**Cours associé :** [Week 02 — Microsoft Entra ID & Azure RBAC](../../../docs/week-02/entra-id.md).

## 1. Architecture et ressources utilisées

Le scénario simule l'arrivée d'un employé de support qui doit **consulter** les ressources d'un projet sans les modifier.

![Architecture de référence du Guided Project](images/50-architecture-new-employee-access.png)

| Ressource / objet | Valeur observée | Fonction |
|---|---|---|
| Resource Group | `rg-gp-access-model` | Scope de l'affectation RBAC |
| Storage Account | `stgpaccessmodelad16` | Ressource de test à consulter |
| Groupe Entra ID | `gp-rg-readers` | Groupe de sécurité, adhésion `Assigned` |
| Utilisateur Entra ID | `Alex Guided Project` | Employé fictif, type `Member` |
| Rôle Azure RBAC | `Reader` | Lecture des ressources sans modification |
| Méthode de connexion temporaire | `Temporary Access Pass` | Accès temporaire de démarrage |

Le Storage Account visible a été configuré en **Standard / Locally Redundant Storage (LRS)**.

## 2. Exercice 1 — Préparer les ressources et les identités

### 2.1. Resource Group et Storage Account

Un Storage Account `stgpaccessmodelad16` est configuré dans le Resource Group `rg-gp-access-model` à l'aide du **portail Azure**.

![Validation du Storage Account](images/51-storage-account-creation-review.png)

La présence effective du Storage Account dans la liste des ressources sera confirmée plus loin depuis le compte de test.

### 2.2. Créer le groupe de sécurité

Dans **Microsoft Entra ID → Groups**, création du groupe :

- **Group type :** `Security` ;
- **Group name :** `gp-rg-readers` ;
- **Membership type :** `Assigned` ;
- **Description :** *Readers for the guided project resource group*.

![Création du groupe de sécurité](images/52-entra-security-group-creation.png)

### 2.3. Créer l'utilisateur de test et l'ajouter au groupe

Dans **Microsoft Entra ID → Users**, création d'un compte interne :

- **Display name :** `Alex Guided Project` ;
- **Mail nickname :** `alexgp` ;
- **User type :** `Member` ;
- **Account enabled :** `Yes`.

![Récapitulatif de création de l'utilisateur](images/53-entra-user-creation-review.png)

La liste Entra ID fait apparaître le compte nouvellement créé à côté du compte principal.

![Deux utilisateurs présents dans Entra ID](images/54-entra-users-list.png)

Enfin, l'onglet **Members** du groupe `gp-rg-readers` confirme qu'**Alex Guided Project** en est membre.

![Vérification de l'appartenance au groupe](images/55-entra-group-membership.png)

## 3. Exercice 2 — Affecter Reader avec Azure RBAC

Depuis le **Resource Group `rg-gp-access-model` → Access control (IAM)**, une affectation de rôle est préparée :

1. Choisir le rôle intégré **Reader**.
2. Sélectionner comme bénéficiaire le groupe de sécurité **`gp-rg-readers`**, et non un utilisateur individuel.
3. Affecter le rôle au **scope du Resource Group**.

![Sélection du rôle Reader](images/56-rbac-reader-role-selection.png)

![Affectation du rôle au groupe gp-rg-readers](images/57-rbac-reader-group-assignment.png)

Dans la page **Role assignments**, le groupe `gp-rg-readers` apparaît avec le rôle **Reader** et le scope correspondant au Resource Group.

![Vérification de l'affectation RBAC](images/58-rbac-role-assignment-verified.png)

**Analyse :** l'utilisateur récupère l'autorisation par son appartenance au groupe. `Reader` permet de consulter les ressources au scope concerné, mais pas d'y créer ou modifier des ressources.

## 4. Exercice 3 — Authentification temporaire et validation des permissions

### 4.1. Vérifier les méthodes d'authentification

Dans **Microsoft Entra ID → Security → Authentication methods → Policies**, les méthodes configurées sont consultées. Le **Temporary Access Pass (TAP)** est activé parmi les méthodes disponibles.

![Politiques des méthodes d'authentification](images/59-entra-authentication-methods-overview.png)

### 4.2. Cibler le groupe pour le TAP

Dans la configuration TAP, la politique est activée et son périmètre est limité à **Select groups → `gp-rg-readers`**.

![Ciblage de gp-rg-readers dans la politique TAP](images/60-tap-policy-target-security-group.png)

### 4.3. Créer un TAP pour le compte de test

Dans la fiche d'`Alex Guided Project`, un Temporary Access Pass est préparé avec les réglages suivants :

- **Activation duration :** `1 hour` ;
- **One-time use :** `Yes` ;
- **Delayed start time :** non coché.

![TAP à usage unique valable une heure](images/61-tap-one-time-activation-1h.png)

L'écran suivant montre la génération du TAP et sa période de validité de **11:02 à 12:02 le 16 octobre 2026**.

![TAP généré et durée de validité](images/62-tap-created-validity.png)

Le TAP est un secret d'authentification à durée limitée. Dans ce lab, il concerne un **compte de test supprimé après l'exercice**.

### 4.4. Connexion et essai de consultation

Une tentative de connexion par mot de passe affiche une erreur ; l'écran propose également la connexion par **Temporary Access Pass**.

![Erreur de connexion par mot de passe et option TAP](images/63-test-user-signin-password-error.png)

Une capture ultérieure montre le portail Azure connecté sous le compte `alexgp` et le **Resource Group `rg-gp-access-model` ouvert** avec le Storage Account `stgpaccessmodelad16` dans les ressources.

![Lecture du Resource Group et de son Storage Account](images/65-reader-existing-resource-group-view.png)

**Résultat positif :** le compte test peut **voir le Resource Group et consulter la liste de ses ressources**. Ce test porte sur la consultation des métadonnées de gestion et ne prouve pas l'accès aux fichiers Blob eux-mêmes.

### 4.5. Test négatif : tentative de créer un Resource Group

Sous le compte de test, une création de Resource Group depuis la Subscription `Azure for Students` est refusée par Azure :

> `You do not have permissions to create resource groups under subscription`.

![Création de Resource Group refusée](images/64-reader-resource-group-creation-denied.png)

**Résultat négatif :** le compte n'est pas autorisé à créer un Resource Group au niveau Subscription, ce qui est cohérent avec l'absence de rôle d'écriture à ce scope.

### 4.6. Test négatif : tentative de déployer un Storage Account

Le compte de test tente ensuite de configurer un nouveau Storage Account. Au moment de **Review + create**, Azure refuse la validation du déploiement avec :

```text
Microsoft.Resources/deployments/validate/action
Code: AuthorizationFailed
```

![Validation du déploiement Storage Account refusée](images/66-reader-storage-deployment-authorizationfailed.png)

**Résultat négatif :** la tentative d'écriture dans le Resource Group est bloquée, comme attendu pour un utilisateur qui ne dispose que du rôle `Reader` sur ce périmètre.

## 5. Synthèse des vérifications

| Test | Résultat attendu | Résultat observé | Statut |
|---|---|---|---|
| Création de l'utilisateur de test | Compte présent dans le tenant | `Alex Guided Project` visible | OK |
| Appartenance à `gp-rg-readers` | Compte membre du groupe | Membre affiché dans Entra ID | OK |
| Affectation RBAC | Groupe `gp-rg-readers` avec `Reader` sur `rg-gp-access-model` | Affectation visible dans IAM | OK |
| Création d'un TAP | Code temporaire valable 1 h et à usage unique | TAP généré et validité affichée | OK |
| Lecture du Resource Group | Consultation autorisée | Groupe et Storage Account visibles | OK |
| Création d'un Resource Group | Création interdite au compte `Reader` | Message de permissions insuffisantes | OK |
| Déploiement d'un Storage Account | Écriture refusée | `AuthorizationFailed` pendant la validation | OK |
| Lecture du contenu Blob | Nécessite une vérification distincte des droits de données | Pas de test visible | Non testé |

## 6. Analyse sécurité

- **Moindre privilège :** le rôle `Reader` est affecté à un groupe et limité au Resource Group requis, plutôt qu'à l'ensemble de l'abonnement.
- **Gestion des identités :** l'affectation à `gp-rg-readers` permet de gérer les accès par appartenance au groupe.
- **Tests positifs et négatifs :** la **lecture réussie** et les **opérations d'écriture refusées** confirment le comportement attendu sur les opérations démontrées.
- **TAP :** un accès temporaire d'une heure et à usage unique limite la fenêtre d'utilisation ; son usage ne suffit toutefois pas à conclure qu'une stratégie MFA ou Conditional Access a été testée.
- **Limites :** les captures n'incluent ni une lecture de données Blob, ni une capture isolant la validation complète d'une connexion par TAP. Les actions d'administration initiales ont été faites avec le compte principal ; elles ne doivent pas être confondues avec les permissions du compte de test.

Aucune mauvaise configuration à remédier n'a été démontrée : ici, **les refus d'autorisation constituent le résultat de sécurité attendu**.

## 7. Nettoyage

Le compte de test et son TAP ont été supprimés à la fin du projet, selon l'état final indiqué après l'exercice. La suppression éventuelle du Resource Group ou du Storage Account n'est pas démontrée par les captures.

## Conclusion

Ce Guided Project a permis de mettre en relation **Entra ID (identités et groupes)** et **Azure RBAC (permissions sur un scope)**. L'accès du compte `Alex Guided Project` au Resource Group est effectivement visible, tandis que les créations de Resource Group et de Storage Account sont refusées.

La notion centrale à retenir est qu'une affectation `Reader` bien ciblée permet à un employé de **consulter l'infrastructure sans lui donner les droits de la modifier**.
