# Week 04 — Configure network security for Azure Storage

**Support :** [Microsoft Learn — Configure network security for Azure Storage](https://learn.microsoft.com/en-us/training/modules/configure-network-security-azure-storage/).  
**Thèmes :** pare-feu Storage, règles réseau, exceptions et private endpoints.  
**Type de session :** cours théorique, sans exercice pratique réalisé.

Ce module explique comment restreindre les sources pouvant atteindre un compte de stockage. Les architectures Contoso et Azure AI décrites dans le support servent d'exemples ; aucune règle réseau n'a été déployée pour cette session.

---

## 1. Comprendre le pare-feu du compte de stockage

Lorsqu'un compte de stockage accepte les connexions de tous les réseaux, la possession d'une autorisation valide peut suffire à atteindre son **endpoint public**. Le pare-feu permet de définir les sources réseau autorisées et de refuser les autres.

Les règles du pare-feu concernent l'accès par **endpoint public**. Le trafic qui passe par un **private endpoint** suit un autre chemin. Dans tous les cas, l'accès réseau ne remplace pas l'autorisation : un client admis par le réseau doit encore posséder les permissions sur les données.

| Contrôle | Source autorisée dans le cours |
|---|---|
| **Virtual network rule** | Un subnet Azure utilisant un service endpoint Storage. |
| **IP network rule** | Une adresse ou plage d'IP publiques. |
| **Resource instance rule** | Une instance précise d'un service Azure pris en charge. |
| **Trusted service exception** | Des services Microsoft figurant sur la liste de confiance Azure Storage. |

![Vue d'ensemble des règles du pare-feu Azure Storage](../../labs/week-04/azure-storage/images/05-firewall-overview.png)

---

## 2. Autoriser un subnet ou une plage IP

Une **virtual network rule** autorise le trafic provenant d'un subnet sélectionné. Le subnet doit utiliser un **service endpoint** pour Azure Storage. Le cours distingue `Microsoft.Storage`, lié à la région du subnet, et `Microsoft.Storage.Global`, destiné aux comptes dans d'autres régions. Le choix doit tenir compte d'une éventuelle bascule régionale.

Une **IP network rule** s'appuie sur des IP **publiques**, par exemple celles d'une sortie réseau d'entreprise. Les plages privées RFC 1918 ne se saisissent pas comme règles IP publiques. Le cours souligne également qu'après activation d'un service endpoint sur un subnet, une ancienne règle fondée sur son IP de sortie publique peut ne plus correspondre au trafic : la règle VNet doit alors être prévue.

![Règle VNet et règle IP dans le scénario du cours](../../labs/week-04/azure-storage/images/06-virtual-network-rules.png)

---

## 3. Autoriser une instance de ressource ou un service de confiance

Certaines ressources Azure fonctionnent sur une infrastructure gérée par Microsoft, hors des VNets administrés par l'utilisateur. Une **resource instance rule** permet de désigner une instance précise par son type et son identifiant de ressource. L'instance doit aussi disposer d'une identité et des droits nécessaires sur le stockage : la règle ouvre le chemin réseau, pas les permissions de données.

L'exception **trusted services** couvre des services de plateforme pris en charge, comme ceux cités dans le cours pour la sauvegarde ou la supervision. Elle est plus large qu'une règle limitée à une instance ; son activation doit donc correspondre au besoin réel.

![Resource instance rule et exception trusted services](../../labs/week-04/azure-storage/images/07-resource-instance-trusted-services.png)

---

## 4. Utiliser un private endpoint

Un **private endpoint** crée une interface avec une IP privée dans un VNet et relie cette interface à un service précis du compte de stockage via **Azure Private Link**. Blob, File, Queue, Table et DFS peuvent nécessiter des endpoints distincts selon les services utilisés.

Le **DNS privé** doit résoudre le nom du service vers l'IP privée depuis les réseaux concernés. Pour Blob Storage, le cours cite la zone `privatelink.blob.core.windows.net`. Sans résolution adaptée, les clients peuvent continuer à viser l'endpoint public.

Un private endpoint peut être combiné avec la désactivation de **Public network access**. Cette désactivation est une étape distincte : elle bloque les accès à l'endpoint public, y compris ceux qui seraient autrement autorisés par les règles du pare-feu. Les clients sur site doivent alors disposer d'un chemin privé et d'une résolution DNS cohérente.

![Accès au stockage par private endpoint et Private Link](../../labs/week-04/azure-storage/images/08-private-endpoints.png)

---

## Points essentiels retenus

1. Les règles réseau filtrent la provenance des connexions à l'**endpoint public** ; les permissions sur les données restent nécessaires.
2. Une règle **VNet** cible un subnet avec service endpoint ; une règle **IP** cible des adresses publiques.
3. Une **resource instance rule** est ciblée sur une instance, tandis que l'exception **trusted services** est plus large.
4. Un **private endpoint** donne un accès privé au service ; désactiver l'accès public et configurer le DNS sont des décisions complémentaires.

**Bilan :** le module présente les options de restriction réseau et leur articulation avec l'autorisation. Les schémas représentent des scénarios du cours, sans test de connectivité personnel documenté.
