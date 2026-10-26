# Week 04 — Implement Microsoft Defender for Storage

**Support :** [Microsoft Learn — Implement Microsoft Defender for Storage](https://learn.microsoft.com/en-us/training/modules/implement-defender-storage/).  
**Thèmes :** détection des menaces, déploiement, analyse antimalware, coûts et acheminement des alertes.  
**Type de session :** cours théorique, sans exercice pratique réalisé.

Le module présente **Microsoft Defender for Storage** comme couche de détection complémentaire aux contrôles d'accès et de réseau. Les comptes de stockage, équipes SOC et flux Contoso utilisés dans les exemples du cours ne sont pas des ressources configurées pendant cette session.

---

## 1. Les capacités étudiées

| Capacité | Rôle |
|---|---|
| **Activity monitoring** | Repérer des comportements suspects dans l'utilisation du stockage, par exemple des accès atypiques ou un usage anormal de SAS. |
| **Malware scanning** | Analyser le contenu des blobs déposés ou déjà présents, selon le mode activé. |
| **Sensitive data threat detection** | Ajouter le contexte de sensibilité des données aux alertes pour aider à les prioriser. |

Le cours compare aussi l'ancien plan Defender for Storage au plan plus récent et présente l'analyse antimalware comme une fonction configurable avec une facturation liée au volume analysé.

![Trois capacités de Microsoft Defender for Storage](../../labs/week-04/azure-storage/images/09-defender-storage-three-pillars.png)

---

## 2. Choisir le périmètre de déploiement

L'activation au niveau de l'**abonnement** couvre les comptes de stockage présents et les nouveaux comptes, sous réserve de la configuration retenue. Une configuration au niveau de la **ressource** permet d'adapter les fonctions à un compte particulier et prévaut sur celle de l'abonnement pour ce compte.

Le cours présente **Azure Policy** pour étendre la configuration à plusieurs abonnements et réduire les écarts de couverture. **Storage Center** sert à consulter l'état de protection des comptes et à repérer ceux qui apparaissent comme *Protected*, *Partly protected* ou *Not protected*.

![Périmètres d'activation et suivi de la couverture](../../labs/week-04/azure-storage/images/10-defender-storage-deployment-coverage.png)

---

## 3. Configurer l'analyse antimalware et ses coûts

L'analyse **on-upload** se déclenche à la création ou à la modification d'un blob lorsque la fonction est activée. L'analyse **on-demand** permet d'examiner du contenu déjà stocké. Le cours distingue la recherche par réputation du hash et l'analyse du contenu complet.

Defender peut écrire des **blob index tags** indiquant le résultat et l'heure du scan. Les résultats cités sont `No threats found`, `Malicious`, `Error` et `Not scanned`. Une application qui traite des fichiers reçus doit attendre et vérifier un résultat approprié avant de les utiliser ; le scan et le blocage dans l'application ne sont pas une seule opération automatique.

Le support décrit des limites de prise en charge, notamment pour les blobs de plus de **50 Go**, ceux du niveau **Archive** et ceux chiffrés avec une **customer-provided key**. Un plafond mensuel et des filtres peuvent limiter le volume d'analyse à l'envoi et les coûts correspondants. Atteindre le plafond réduit la couverture des nouveaux dépôts ; cette limite doit donc être surveillée.

![Flux d'analyse des blobs et résultats utilisables par les applications](../../labs/week-04/azure-storage/images/11-malware-scanning-flow-cost-controls.png)

La partie « Block / Quarantine » du schéma illustre une **réponse à mettre en place** après détection, par exemple avec des règles d'accès ou une automatisation. Les tags seuls ne constituent pas une quarantaine.

La **sensitive data threat detection** enrichit les alertes avec le contexte de classification disponible ; elle n'est pas décrite comme un nouveau type d'alerte indépendant.

---

## 4. Acheminer les alertes et vérifier la couverture

Le cours présente trois mécanismes :

- **Notifications par e-mail** dans Defender for Cloud pour prévenir les destinataires définis, notamment sur les alertes graves.
- **Microsoft Sentinel** pour centraliser les alertes et incidents avec d'autres sources de sécurité.
- **Suppression rules** pour limiter un bruit d'alerte connu, avec des conditions aussi précises que possible afin de ne pas masquer une vraie menace.

La validation proposée dans le support consiste à vérifier l'état des comptes dans **Storage Center**, la présence d'un résultat d'analyse sur un blob test et l'arrivée d'**alertes de démonstration** aux destinations configurées. Ce sont des vérifications expliquées par le cours, **non réalisées** dans cette session.

![Acheminement des alertes et vérifications présentées dans le cours](../../labs/week-04/azure-storage/images/12-alert-routing-validation.png)

---

## Points essentiels retenus

1. Defender for Storage ajoute la **détection** aux contrôles de prévention du compte et du réseau.
2. Le périmètre d'activation et les paramètres propres à chaque compte déterminent la couverture réelle.
3. L'analyse antimalware exige une gestion des **résultats**, des **limites** et des **coûts**.
4. Une alerte n'est utile que si son **acheminement** et sa réception sont vérifiés.

**Bilan :** ce module décrit une méthode de déploiement et de validation de Defender for Storage. Aucune protection, analyse de fichier ou alerte réelle n'est attestée par les éléments de cette session.
