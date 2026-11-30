# Natsu / Medulla — Des alertes OpenSearch à l’analyse des vulnérabilités

[Français](#français) · [English](#english)

## Français

**Abdelkarim Rezgui · Stage de sept mois en 2025 · Intégration applicative et observabilité**

### Le besoin

Pour enquêter sur des événements système et de sécurité, il fallait pouvoir retrouver les journaux au même endroit, les filtrer par utilisateur ou dans le temps, puis signaler certains comportements à partir de règles explicites. Mon rôle a été de rendre cette chaîne utilisable, du premier assemblage sous Docker jusqu’à la vérification des événements et des alertes dans OpenSearch.

### Architecture

```mermaid
flowchart TD
    A["Journaux Windows et Linux"] --> B["Fluent Bit · collecte"]
    B --> C["Data Prepper · extraction et enrichissement MITRE ATT&CK"]
    C --> D["OpenSearch · indexation"]
    D --> E["Tableaux de bord"]
    D --> F["Règles et alertes"]
    F --> G["Webhook et runner FastAPI"]
    G --> H["CVE Checker"]
```

### Trois itérations de déploiement

1. **Docker.** J’ai assemblé les composants dans un prototype pour vérifier la collecte, le traitement et l’indexation des événements.
2. **VM et serveur.** J’ai poursuivi l’intégration dans un environnement réparti entre une machine virtuelle et un serveur.
3. **Tout sur serveur.** J’ai ensuite regroupé les composants de la chaîne sur le serveur.

### Ce que j’ai réalisé

| Étape | Ma contribution |
| --- | --- |
| Collecte et intégration | J’ai assemblé le prototype sous Docker et repris la configuration des collecteurs et du pipeline pour prendre en charge différents formats de journaux système et d’authentification. |
| Débogage | Lorsqu’un problème de configuration YAML empêchait Data Prepper de charger son pipeline, j’ai utilisé les journaux des conteneurs et validé les composants un par un. J’ai ensuite affiné les motifs Grok et vérifié que les événements indexés contenaient le champ utilisateur attendu. |
| Enrichissement | J’ai ajouté dans Data Prepper des champs de tactique et de technique MITRE ATT&CK pour contextualiser les événements associés aux scénarios couverts. |
| Visualisation | J’ai construit des vues sur les utilisateurs les plus actifs, l’évolution des événements dans le temps et les messages ou commandes les plus fréquents. |
| Alerting | J’ai configuré un moniteur OpenSearch pour repérer des échecs de connexion répétés et raccordé un webhook de test. |

### Ce que les essais ont montré

- **Ingestion et indexation.** Les événements de la chaîne Docker étaient consultables dans OpenSearch, avec un champ utilisateur exploitable pour les filtres et les agrégations.
- **Déclenchement d’une alerte.** Le rapport d’activité consigne un déclenchement observé dans OpenSearch Dashboards à partir de journaux réels.
- **Périmètre de validation.** La recette automatisée sur VM figurait parmi les tâches restantes dans le document de suivi. Les rapports ne donnent ni mesures de débit ou de latence, ni taux de faux positifs. La détection vérifiée reposait sur une règle de seuil. La détection statistique restait une piste d’évolution.

### Scanner CVE — Relier les alertes à l’inventaire logiciel

Le projet associait la détection dans OpenSearch à une seconde question d’investigation : **quelles vulnérabilités peuvent concerner la machine signalée ?** Dans le prototype, j’ai fait en sorte qu’une alerte OpenSearch déclenche automatiquement le CVE Checker via un webhook et un runner FastAPI.

J’ai développé le **CVE Checker** en Python. Il récupère l’inventaire logiciel Medulla/GLPI, identifie les produits correspondants dans la NVD, puis filtre les CVE selon leur score CVSS. J’ai utilisé un cache local pour limiter les appels à l’API NVD. La correspondance entre noms de logiciels et identifiants CPE restait un point de vigilance : une correspondance imprécise pouvait fausser les résultats.

Le rapport de stage indique que le scanner produisait des rapports JSON et créait des tickets GLPI. Il décrit aussi un tableau CVE par machine dans Medulla, avec des actions manuelles de réanalyse, de création de ticket et de lancement de playbook. Le raccordement du scanner à GLPI fonctionnait. J’ai aussi exploré cron pour la planification des tâches et Ansible pour la remédiation. Le raccordement de ces deux briques à la chaîne restait à faire.

### Autre mission — Utiliser Medulla pour gérer un parc informatique

J’ai utilisé Medulla du point de vue d’un gestionnaire de parc. J’ai manipulé les paquets logiciels, les groupes de machines et les comptes utilisateurs, ainsi que les politiques de gestion du parc. J’ai également utilisé la console pour déployer des paquets et des mises à jour sur des groupes de machines.

### Autre mission — Automatiser la traduction de la documentation

J’ai relié BookStack à LibreTranslate via un webhook et une intégration Python. La difficulté était de conserver la hiérarchie **livre → chapitre → page** quand un document changeait. J’ai revu la logique d’association, ajouté un outil de maintenance des correspondances entre sources et traductions, puis vérifié manuellement les requêtes HTTP et leurs réponses avec Postman. Les modifications manuelles dans BookStack pouvaient encore désynchroniser certaines correspondances.

**Projets publics associés** · [UEBA Log Detection](https://github.com/Arzgui/ueba-log-detection) · [CVE Vulnerability Scanner](https://github.com/Arzgui/cve-vulnerability-scanner) · [BookStack Translation Automation](https://github.com/Arzgui/bookstack-translation-automation)

---

## English

**Abdelkarim Rezgui · Seven-month internship in 2025 · Application integration and observability**

### The operational need

Investigating system and security events required a central place to find logs, filter them by user or time, and flag selected behaviours using explicit rules. My role was to make that workflow usable, from the first Docker prototype through to checking indexed events and alerts in OpenSearch.

### Architecture

```mermaid
flowchart TD
    A["Windows and Linux logs"] --> B["Fluent Bit · collection"]
    B --> C["Data Prepper · field extraction and MITRE ATT&CK enrichment"]
    C --> D["OpenSearch · indexing"]
    D --> E["Dashboards"]
    D --> F["Rules and alerts"]
    F --> G["Webhook and FastAPI runner"]
    G --> H["CVE Checker"]
```

### Three deployment iterations

1. **Docker.** I assembled the components in a prototype to verify event collection, processing and indexing.
2. **VM and server.** I continued integration in an environment split between a virtual machine and a server.
3. **Server-only deployment.** I then brought the pipeline components together on the server.

### My contributions

| Stage | My work |
| --- | --- |
| Collection and integration | I assembled the Docker prototype and revised the collector and pipeline configuration to handle several system and authentication log formats. |
| Troubleshooting | When a YAML configuration issue prevented Data Prepper from loading its pipeline, I used container logs and validated each component separately. I then refined the Grok patterns and checked that indexed events contained the expected user field. |
| Enrichment | I added MITRE ATT&CK tactic and technique fields in Data Prepper to give analysts context on events from the covered scenarios. |
| Visualisation | I built views for the most active users, event activity over time, and the most frequent messages or commands. |
| Alerting | I configured an OpenSearch monitor for repeated login failures and connected a test webhook. |

### What the tests showed

- **Ingestion and indexing.** Events from the Docker pipeline were searchable in OpenSearch, with a user field available for filtering and aggregation.
- **Alert triggering.** The activity report records an alert observed in OpenSearch Dashboards using real logs.
- **Validation scope.** The progress notes listed automated acceptance testing on the VM as pending. The reports provide no throughput, latency or false-positive measurements. The verified detection used a threshold rule. Statistical anomaly detection remained a possible extension.

### CVE Scanner — Connecting alerts to software inventory

The project paired OpenSearch detection with a second investigation question: **which vulnerabilities might affect the flagged machine?** In the prototype, I set up an OpenSearch alert to automatically trigger the CVE Checker through a webhook and a FastAPI runner.

I developed the **CVE Checker** in Python. It reads software inventory from Medulla/GLPI, matches the software to products in the NVD, and filters CVEs by CVSS score. I used a local cache to reduce calls to the NVD API. Matching software names to CPE identifiers remained a source of uncertainty, since inaccurate matches could affect the results.

The internship report records JSON reports and GLPI ticket creation, along with a per-machine CVE view in Medulla offering manual actions for rescanning, creating a ticket and launching a playbook. The scanner’s integration with GLPI was working. I also explored cron for task scheduling and Ansible for remediation. Connecting those components to the workflow was still pending.

### Related assignment — Using Medulla for endpoint management

I used Medulla from an IT fleet operator’s perspective. I worked with software packages, device groups, user accounts and endpoint management policies. I also used the console to deploy packages and updates to groups of devices.

### Related assignment — Automating documentation translation

I connected BookStack and LibreTranslate through a webhook and a Python integration. The challenge was to preserve the **book → chapter → page** hierarchy when a document changed. I revised the mapping logic, added a maintenance tool for source-to-translation mappings, and checked HTTP requests and responses manually with Postman. Manual edits in BookStack could still put some mappings out of sync.

**Related public projects** · [UEBA Log Detection](https://github.com/Arzgui/ueba-log-detection) · [CVE Vulnerability Scanner](https://github.com/Arzgui/cve-vulnerability-scanner) · [BookStack Translation Automation](https://github.com/Arzgui/bookstack-translation-automation)
