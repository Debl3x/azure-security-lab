# Azure Security Lab

Projet réalisé dans le cadre de mon **Master 2 Cybersécurité**.

L'objectif de ce projet est de découvrir progressivement l'environnement **Microsoft Azure**, de comprendre ses principaux mécanismes de sécurité, puis d'appliquer ces connaissances à un **audit de sécurité cloud**.

Le projet est organisé en deux phases :

- **Bloc 1 — Azure & Cloud Security : 5 octobre → 30 octobre 2026**
- **Bloc 2 — Audit et durcissement Cloud : 30 novembre → 18 décembre 2026**

Entre les deux périodes, le projet est mis en pause en raison des cours.

---

## Objectifs

Ce projet doit me permettre de développer une compréhension pratique de la sécurité dans Azure autour de plusieurs axes :

- architecture Azure ;
- Microsoft Entra ID ;
- IAM et Azure RBAC ;
- Managed Identities ;
- réseaux Azure ;
- Storage Accounts ;
- Azure Key Vault ;
- principe du moindre privilège ;
- mauvaises configurations Cloud ;
- analyse de chemins d'attaque ;
- pentest d'environnements Azure ;
- remédiation et retest.

L'objectif n'est pas uniquement de déployer des ressources Azure, mais de comprendre leurs **relations de confiance, leurs permissions et leur impact sur la sécurité**.

Une question guidera notamment les différents labs :

> Si cette ressource ou cette identité est compromise, jusqu'où un attaquant peut-il aller ?

---

# Bloc 1 — Azure & Cloud Security

**Période : 5 octobre → 30 octobre 2026**

Cette première partie est consacrée à l'apprentissage d'Azure et à la construction progressive d'un environnement de test.

## Semaine 1 — Azure Fundamentals

### Sujets étudiés

- Cloud Computing
- IaaS / PaaS / SaaS
- Cloud public, privé et hybride
- CapEx / OpEx
- Shared Responsibility Model
- Tenant
- Subscription
- Resource Group
- Azure Resource Manager
- Regions et Availability Zones
- Azure Portal
- Azure CLI

### Lab

Construction d'une première infrastructure :

```text
Azure Subscription
       │
       ▼
Resource Group
       │
       ▼
Virtual Network
       │
       ▼
Subnet
       │
       ▼
Linux VM
       │
       ▼
Public IP
       │
       ▼
SSH
```

L'environnement est ensuite détruit puis reconstruit afin de limiter progressivement la dépendance aux tutoriels.

---

## Semaine 2 — Networking & Microsoft Entra ID

### Azure Networking

Étude de :

- Virtual Network ;
- Subnet ;
- Network Interface ;
- Public / Private IP ;
- Network Security Group ;
- DNS ;
- Routing ;
- NAT ;
- VNet Peering.

### Lab réseau

```text
                 VNet
                  │
         ┌────────┴────────┐
         │                 │
    subnet-web       subnet-internal
         │                 │
      VM-Web          VM-Internal
         │
    Public IP
```

Plusieurs règles NSG sont testées afin de comprendre précisément pourquoi une communication réseau est autorisée ou bloquée.

Des configurations volontairement trop permissives sont également mises en place puis corrigées.

### Microsoft Entra ID

Étude de :

- Users ;
- Groups ;
- Roles ;
- Authentication ;
- Authorization ;
- MFA ;
- Conditional Access.

Une attention particulière est portée à la différence entre :

```text
Microsoft Entra ID
        │
        └── Qui suis-je ?

Azure RBAC
        │
        └── Qu'ai-je le droit de faire ?
```

---

## Semaine 3 — IAM, RBAC & Managed Identities

Cette semaine est consacrée à la gestion des permissions dans Azure.

### Azure RBAC

Étude des principaux rôles :

- Reader ;
- Contributor ;
- Owner ;
- User Access Administrator.

Ainsi que des différents scopes :

```text
Management Group
       │
       ▼
Subscription
       │
       ▼
Resource Group
       │
       ▼
Resource
```

Plusieurs utilisateurs et ressources sont utilisés afin de tester concrètement les conséquences des différentes affectations RBAC.

### Managed Identities

Étude de :

- System-assigned Managed Identity ;
- User-assigned Managed Identity ;
- Service Principal ;
- App Registration ;
- Access Token.

Architecture étudiée :

```text
VM
 │
 ▼
Managed Identity
 │
 ▼
Azure Token
 │
 ▼
RBAC
 │
 ▼
Azure Resource
```

L'objectif est notamment de comprendre les conséquences de la compromission d'une ressource possédant une identité Azure.

---

## Semaine 4 — Storage, Key Vault & Security Lab

### Azure Storage

Étude de :

- Storage Account ;
- Blob Storage ;
- Containers ;
- Access Keys ;
- Shared Access Signature ;
- Public Access ;
- Azure RBAC ;
- Network Restrictions ;
- Private Endpoints.

Des mauvaises configurations sont volontairement créées afin d'étudier leur impact.

### Azure Key Vault

Étude de :

- Secrets ;
- Keys ;
- Certificates ;
- RBAC ;
- Managed Identities ;
- Private Access ;
- Least Privilege.

### Lab final du Bloc 1

Les différents concepts sont réunis dans une même infrastructure :

```text
                       INTERNET
                           │
                           ▼
                       Linux VM
                           │
                    Managed Identity
                           │
             ┌─────────────┴─────────────┐
             │                           │
             ▼                           ▼
      Storage Account                Key Vault
             │                           │
         Fake Files                  Fake Secrets
             │                           │
             └────────── RBAC ──────────┘


                  Azure Virtual Network
                           │
                 ┌─────────┴─────────┐
                 │                   │
             Web Subnet        Internal Subnet
                 │
                NSG
```

Plusieurs mauvaises configurations sont volontairement introduites :

1. Storage trop accessible ;
2. NSG trop permissif ;
3. Managed Identity disposant de permissions excessives ;
4. scope RBAC trop large ;
5. accès inutile à Key Vault.

Chaque problème est analysé selon la méthodologie :

```text
Misconfiguration
       │
       ▼
Security Risk
       │
       ▼
Potential Impact
       │
       ▼
Remediation
       │
       ▼
Retest
```

---

# Bloc 2 — Audit et durcissement Cloud

**Période : 30 novembre → 18 décembre 2026**

Cette partie combine le retour d'expérience du déploiement AzureGoat et un audit local de son infrastructure Terraform.

## Semaine 5 — AzureGoat

Les tentatives de déploiement du modèle officiel et de son fork sont documentées dans les [notes de semaine 5](docs/week-05/notes.md). Le déploiement complet a été bloqué par les restrictions régionales de l'abonnement Azure for Students et d'Azure Automation.

## Semaine 6 — Audit Terraform et transition vers les exercices hébergés

**Première moitié de semaine.** Auditer les deux configurations Terraform d'AzureGoat à partir des [sources épinglées](terraform/azuregoat/README.md). Utiliser Checkov et une revue du code pour documenter trois constats sur le stockage, le réseau ou les permissions. Retester au moins une correction sur une copie locale.

**Deuxième moitié de semaine.** Commencer les exercices hébergés pour poursuivre la pratique malgré les restrictions rencontrées sur Azure for Students. Choisir un premier exercice de l'[Advent of Cyber 2026](https://tryhackme.com/adventofcyber26), lancé le 1er décembre.

## Semaine 7 — Exercices pratiques et bilan Cloud

Sélectionner des activités gratuites de [TryHackMe Advent of Cyber](https://tryhackme.com/adventofcyber26) et de [HTB Academy Tier 0](https://help.hackthebox.com/en/articles/12256202-introduction-to-htb-academy). Privilégier les exercices qui recoupent les sujets du projet, notamment le réseau, les accès ou l'analyse de journaux, selon le catalogue disponible.

**Livrable** — Un bilan court avec les résultats de l'audit et du retest Terraform, les exercices effectivement terminés et les liens concrets avec les contrôles de sécurité cloud étudiés.

---

# Structure du repository

```text
azure-security-lab/
│
├── README.md
│
├── docs/
│   ├── architecture.md
│   ├── resources.md
│   ├── notes.md
│   └── commands.md
│
├── labs/
│   ├── week-01/
│   ├── week-02/
│   ├── week-03/
│   ├── week-04/
│   └── azuregoat/
││
├── security/
│   ├── misconfigurations.md
│   ├── attack-paths.md
│   └── remediation.md
│
├── reports/
│   ├── month-01-mini-audit.md
│   └── final-pentest-report.md
│
├── diagrams/
│   └── architecture.png
│
└── terraform/
    ├── README.md
    └── azuregoat/
```

---

# Documentation des labs

Chaque lab contient autant que possible :

- les objectifs ;
- l'architecture utilisée ;
- les ressources Azure déployées ;
- les commandes importantes ;
- les tests réalisés ;
- les résultats obtenus ;
- les difficultés rencontrées ;
- les observations de sécurité ;
- les remédiations ;
- les retests ;
- les connaissances acquises.

Les mauvaises configurations sont étudiées selon une logique commune :

```text
Vulnerable Configuration
          ↓
        Attack
          ↓
        Impact
          ↓
      Root Cause
          ↓
     Remediation
          ↓
        Retest
```

---

# Technologies et outils

- Microsoft Azure
- Microsoft Entra ID
- Azure CLI
- Azure RBAC
- Azure Virtual Network
- Network Security Groups
- Azure Storage
- Azure Key Vault
- Managed Identities
- AzureGoat
- Linux
- SSH
- Git / GitHub
- Terraform
- Checkov

---

# Sécurité

Toutes les manipulations offensives présentées dans ce repository sont réalisées dans des **environnements de laboratoire contrôlés et autorisés**.

Les données, identifiants, secrets et documents utilisés dans les différents scénarios sont fictifs.

Aucun secret, token ou identifiant Azure réel ne doit être publié dans ce repository.

---

# Résultat attendu

À la fin du projet, je dois être capable de lire une configuration Terraform Azure, d'évaluer les risques liés au stockage, au réseau et aux identités, puis de proposer et vérifier des remédiations. Le rapport final distingue les résultats de l'analyse statique des validations qui nécessiteraient un environnement Azure opérationnel.
