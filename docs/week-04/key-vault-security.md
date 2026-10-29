# Week 04 — Secure Azure Key Vault

**Support :** cours théorique transmis dans `4.4.zip` — déploiement sécurisé, contrôle des accès et sécurité réseau d'Azure Key Vault.  
**Thèmes :** SKU, protection contre la suppression, Azure Policy, plans de contrôle et de données, Azure RBAC, PIM, pare-feu et accès privé.  
**Type de session :** cours théorique, sans déploiement ni vérification Azure personnelle documentée.

Les exemples d'organisation et de charges de travail du support servent à expliquer les choix de sécurité. Les captures sont des illustrations du cours : elles ne prouvent pas qu'un coffre, une politique ou un endpoint a été configuré dans mon abonnement.

---

## 1. Définir une base de sécurité dès la création

### Choisir le niveau du coffre

Le cours distingue deux niveaux pour Azure Key Vault :

| Niveau | Usage présenté dans le cours |
|---|---|
| **Standard** | Gestion des secrets et de clés protégées par logiciel, adaptée aux besoins courants d'application. |
| **Premium** | Clés protégées par un module matériel HSM lorsque les exigences de conformité imposent cette protection. |

Le choix du niveau dépend donc des exigences applicables aux clés et aux opérations cryptographiques. Le support insiste sur la nécessité de le définir dans la spécification du coffre avant son déploiement.

### Prévenir la perte définitive des objets

**Soft delete** conserve temporairement les clés, secrets, certificats ou coffres supprimés afin de permettre leur récupération. La durée de rétention, comprise dans le support entre **7 et 90 jours**, doit être choisie à la création selon les besoins de restauration. Le cours indique que soft delete est activé par défaut sur les nouveaux coffres et ne peut plus être désactivé.

**Purge protection** empêche la suppression définitive pendant cette période de rétention, même lorsqu'une identité dispose de droits de purge. Une fois activée, cette protection ne peut pas être désactivée. Elle est particulièrement importante pour les clés qui protègent des données chiffrées : leur destruction définitive peut rendre les données illisibles.

La capture du portail illustre un coffre avec **90 jours** de rétention, soft delete activé et purge protection sélectionnée. Elle représente une configuration d'exemple du support, sans preuve d'un déploiement réalisé pendant cette session.

![Options de récupération et protection contre la purge d'un coffre](../../labs/week-04/azure-key-vault/images/01-soft-delete-purge-protection.png)

### Suivre la conformité avec Azure Policy

Le cours présente deux définitions de politique : **Key vaults should have soft delete enabled** et **Key vaults should have deletion protection enabled**. La première aide à repérer les coffres sans soft delete ; la seconde permet de vérifier la protection contre la purge et d'envisager un effet **Deny** pour les nouvelles créations non conformes.

Une affectation au niveau de l'abonnement ou d'un management group peut couvrir plusieurs équipes. L'image montre les définitions disponibles dans Azure Policy. Elle ne montre ni leur affectation ni une remédiation exécutée.

![Définitions Azure Policy liées à la protection des coffres](../../labs/week-04/azure-key-vault/images/02-key-vault-policy-definitions.png)

---

## 2. Séparer l'administration du coffre et l'accès à son contenu

### Plans de contrôle et de données

Le **control plane** correspond à l'administration de la ressource via Azure Resource Manager : création du coffre, paramètres réseau et métadonnées. Le **data plane** concerne les objets conservés dans le coffre : clés, secrets et certificats. Les deux passent par Microsoft Entra ID pour l'authentification, mais leurs autorisations sont distinctes.

Un droit d'administration du coffre n'implique donc pas automatiquement le droit de lire ses secrets. Cette séparation aide à attribuer seulement les permissions nécessaires à chaque identité.

![Séparation du plan de contrôle et du plan de données Key Vault](../../labs/week-04/azure-key-vault/images/03-key-vault-access-planes.png)

### Utiliser des rôles adaptés

Le support recommande **Azure RBAC** pour les nouveaux coffres plutôt que les anciennes **access policies**. Avec le modèle par politiques d'accès, une identité qui peut modifier la configuration du coffre peut potentiellement s'attribuer des droits sur son contenu. Dans le modèle RBAC, la gestion des affectations de rôles requiert une permission distincte.

| Rôle cité dans le cours | Usage décrit |
|---|---|
| **Key Vault Secrets User** | Lire les valeurs de secrets nécessaires à une application ou à une identité managée. |
| **Key Vault Certificates Officer** | Gérer le cycle de vie des certificats. |
| **Key Vault Purge Operator** | Effectuer une purge dans les cas de retrait ou de récupération prévus. |
| **Key Vault Administrator** | Administrer les objets du coffre ; à réserver aux besoins élevés et encadrés. |

Le cours recommande de choisir le rôle le plus restreint compatible avec la charge de travail et de privilégier des affectations au périmètre du coffre lorsque ce périmètre correspond à l'application.

### Limiter les privilèges humains permanents

**Microsoft Entra Privileged Identity Management (PIM)** permet de rendre un rôle élevé *éligible*, puis de l'activer pendant une durée limitée avec les contrôles configurés : justification, approbation et vérification MFA. L'activation laisse une trace d'audit. Le support l'applique notamment aux accès humains de type **Key Vault Administrator**.

Pour une identité d'application ou d'agent qui ne peut pas effectuer une activation interactive, le cours décrit des affectations actives limitées dans le temps et assorties du rôle minimal nécessaire. **Conditional Access** peut ajouter des conditions d'accès indépendantes des rôles.

---

## 3. Réduire l'exposition réseau

L'autorisation et le réseau sont deux contrôles distincts : même si une requête doit être authentifiée, le point de terminaison peut rester joignable publiquement. Le cours compare plusieurs moyens de limiter les chemins vers le **data plane** de Key Vault.

| Modèle étudié | Effet et limite principale |
|---|---|
| **Pare-feu avec adresses IP** | Autorise des adresses IPv4 ou plages CIDR explicites ; le point de terminaison reste public et la liste demande un suivi. |
| **Service endpoints VNet** | Autorisent des sous-réseaux Azure définis et acheminent leur trafic sur le réseau Azure ; le point de terminaison public subsiste. |
| **Private endpoint** | Donne au coffre une adresse privée dans un VNet ; avec un DNS privé adapté et l'accès public désactivé, l'accès passe par le réseau privé. |
| **Network Security Perimeter** | Définit un périmètre logique entre plusieurs services PaaS, avec des règles dédiées, pour les cas décrits dans le support. |
| **Trusted services bypass** | Exception à examiner pour certains services Microsoft qui doivent atteindre le coffre ; son périmètre doit être vérifié avant activation. |

Pour le scénario de **private endpoint**, le cours associe la ressource Private Link à la zone DNS privée `privatelink.vaultcore.azure.net`. Le DNS doit permettre aux clients concernés de résoudre le nom du coffre vers l'adresse privée. L'accès public ne doit être désactivé qu'une fois le chemin privé prêt, afin d'éviter de bloquer les utilisateurs et services légitimes.

Le schéma suivant aide à choisir un modèle d'isolation selon la sensibilité des données et la façon dont la charge de travail est hébergée. C'est un outil de décision du cours, pas le résultat d'un test réseau effectué ici.

![Choix du modèle d'isolation réseau de Key Vault](../../labs/week-04/azure-key-vault/images/04-key-vault-isolation-model.png)

Le support précise que les règles réseau du coffre concernent l'accès à ses données. Les opérations d'administration via Azure Resource Manager suivent le plan de contrôle. Il rappelle aussi que les plages d'adresses privées RFC 1918 ne servent pas de règles d'autorisation IP publiques.

---

## Points essentiels retenus

1. Définir le **SKU**, la durée de rétention et la **purge protection** avant de mettre un coffre en service.
2. Séparer les droits d'administration du coffre de l'accès aux **clés, secrets et certificats**.
3. Attribuer des rôles **Azure RBAC** limités, avec une élévation temporaire pour les accès humains sensibles.
4. Choisir un chemin réseau cohérent avec la sensibilité des données, puis vérifier la résolution DNS et les dépendances des services.

**Bilan :** cette session présente des mesures de prévention pour Azure Key Vault. Les procédures du support sont étudiées comme du cours ; aucune création de coffre, affectation de rôle, politique Azure ou restriction réseau n'est attestée par les éléments fournis.
