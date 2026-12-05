# 🛡️ Mini-SOC Lab — Wazuh, TheHive, Cortex & Suricata

> **Kit de déploiement et de configuration d'un mini Security Operations Center (SOC)** basé sur Ubuntu et VirtualBox. Ce laboratoire met en œuvre la collecte des journaux, la détection d'événements de sécurité, l'analyse réseau, la gestion des incidents et la réponse active.

![Wazuh](https://img.shields.io/badge/Wazuh-SIEM-0078C8?style=for-the-badge)
![TheHive](https://img.shields.io/badge/TheHive-Incident%20Response-2E3E55?style=for-the-badge)
![Suricata](https://img.shields.io/badge/Suricata-IDS-EF2D27?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Linux-E95420?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-Integration-3776AB?style=for-the-badge)

## 📌 Présentation du projet

Ce projet consiste à construire un environnement SOC composé de trois machines virtuelles Ubuntu interconnectées.

L'objectif est de reproduire une infrastructure de supervision de sécurité permettant de détecter des événements suspects, de centraliser les alertes et de faciliter leur traitement par un analyste SOC.

Le laboratoire combine plusieurs outils complémentaires :

- **Wazuh** : collecte des événements, surveillance de l'intégrité des fichiers (FIM), analyse des journaux et génération d'alertes.
- **Suricata** : détection des activités réseau suspectes à l'aide de règles IDS.
- **TheHive** : centralisation et gestion des alertes et incidents de sécurité.
- **Cortex** : enrichissement et analyse des observables à l'aide d'analyseurs compatibles.
- **DVWA** : application volontairement vulnérable utilisée comme cible de test.
- **Python et Bash** : automatisation et intégration entre les différents composants.

Le dépôt contient les configurations personnalisées, les règles de détection et les scripts nécessaires à la reproduction du laboratoire.

## 🎯 Objectifs

- Concevoir une architecture SOC distribuée sur plusieurs machines virtuelles.
- Centraliser les événements de sécurité avec Wazuh.
- Surveiller l'intégrité des fichiers système.
- Détecter des tentatives d'attaques Web à partir des journaux Apache.
- Identifier des anomalies réseau avec Suricata.
- Transmettre des alertes sélectionnées de Wazuh vers TheHive.
- Enrichir les observables avec Cortex.
- Configurer des mécanismes de réponse active avec Wazuh.
- Documenter et tester les mécanismes de détection et de réponse.

## 🏗️ Architecture du laboratoire

L'infrastructure est organisée autour de trois machines virtuelles.

| Machine | Rôle | Composants |
|---|---|---|
| VM1 — DVWA | Machine surveillée | Ubuntu, Apache, DVWA, Wazuh Agent, Suricata |
| VM2 — Wazuh | Serveur de supervision | Wazuh Manager, Indexer, Dashboard, scripts d'intégration |
| VM3 — TheHive | Gestion des incidents | TheHive, Cortex, Docker, Cassandra, Elasticsearch |

### Architecture logique

```text
                 VM3 — INCIDENT RESPONSE
              ┌──────────────────────────┐
              │        TheHive           │
              │        Cortex            │
              │                          │
              │  Alertes / Incidents     │
              │  Analyse des observables │
              └────────────┬─────────────┘
                           │
                    API REST / HTTP
                           │
                           ▼
                 VM2 — SIEM / SOC
              ┌──────────────────────────┐
              │     Wazuh Manager        │
              │     Wazuh Indexer        │
              │     Wazuh Dashboard      │
              │                          │
              │  Corrélation et alertes  │
              └────────────┬─────────────┘
                           │
                    Agent Wazuh
                           │
                           ▼
                  VM1 — MACHINE CIBLE
              ┌──────────────────────────┐
              │        Apache            │
              │         DVWA             │
              │      Suricata IDS        │
              │      Wazuh Agent         │
              │                          │
              │  Journaux et événements  │
              └──────────────────────────┘
```

### Plan d'adressage IP

| Machine | Réseau Host-only | Réseau interne |
|---|---|---|
| VM1 — DVWA | `192.168.56.101` | `10.0.0.1` |
| VM2 — Wazuh | `192.168.56.102` | `10.0.0.2` |
| VM3 — TheHive | `192.168.56.103` | `10.0.0.3` |

Les adresses correspondent à la configuration de mon laboratoire VirtualBox. Elles peuvent être adaptées à un autre environnement.

## ⚙️ Technologies utilisées

| Catégorie | Outils | Utilisation |
|---|---|---|
| SIEM | Wazuh | Collecte, analyse et alertes |
| IDS | Suricata | Surveillance et détection réseau |
| Incident Response | TheHive | Gestion des alertes et incidents |
| Threat Analysis | Cortex | Analyse des observables |
| Application de test | DVWA | Simulation d'événements Web |
| Serveur Web | Apache | Hébergement de DVWA et journaux HTTP |
| Conteneurisation | Docker Compose | Déploiement des services VM3 |
| Scripting | Python, Bash | Automatisation et intégration |
| Virtualisation | VirtualBox | Infrastructure du laboratoire |
| Système | Ubuntu Server | Environnement des machines virtuelles |

## 🔍 Fonctionnalités et mécanismes de sécurité

### 1. File Integrity Monitoring (FIM)

Surveillance des fichiers sensibles et détection des modifications :

- `/etc/passwd`
- `/etc/group`
- Répertoire de l'application DVWA
- Fichiers de test dédiés

Une modification contrôlée d'un fichier ou la création d'un utilisateur temporaire permet de vérifier le mécanisme FIM.

### 2. Détection des attaques Web

Collecte et analyse des journaux Apache afin d'identifier différents comportements suspects :

| Scénario | Source de détection |
|---|---|
| Tentative de force brute | Requêtes répétées vers `login.php` |
| SQL Injection | Paramètres suspects dans les URL |
| Cross-Site Scripting (XSS) | Motifs suspects dans les requêtes HTTP |
| Path Traversal | Tentatives d'accès à des chemins sensibles |
| Volume anormal de requêtes HTTP | Règles de fréquence et de corrélation |

Les règles personnalisées Wazuh utilisent notamment les identifiants suivants dans le laboratoire :

| Identifiant | Description |
|---|---|
| `100110` | Détection d'une tentative de connexion DVWA |
| `100111` | Corrélation de tentatives répétées |
| `100100` / `100101` | Règles personnalisées de détection XSS |
| `100120` / `100121` | Détection d'un volume anormal de requêtes |
| `100200` | Détection personnalisée d'une modification de `/etc/passwd` |
| `100300` | Détection personnalisée de Path Traversal |

Les identifiants de règles sont propres à la configuration du laboratoire. Leur déclenchement dépend des décodeurs, des règles parentes et des journaux effectivement reçus.

### 3. Détection réseau avec Suricata

Suricata analyse le trafic réseau observé par VM1.

Une règle locale permet notamment de rechercher un volume inhabituel de requêtes ICMP Echo Request.

Les événements sont enregistrés dans :

```text
/var/log/suricata/fast.log
/var/log/suricata/eve.json
```

Le fichier `eve.json` est ensuite collecté par l'agent Wazuh pour permettre la centralisation des événements.

### 4. Intégration Wazuh → TheHive

Une intégration Python permet de transmettre certaines alertes Wazuh à TheHive via son API REST.

Le mécanisme comprend :

1. Lecture d'une alerte Wazuh au format JSON.
2. Extraction des informations utiles : règle, niveau, agent et journal.
3. Identification des observables disponibles, comme les adresses IP et les URL.
4. Construction d'un objet d'alerte compatible avec l'API utilisée.
5. Transmission à TheHive.
6. Vérification et traitement par l'analyste SOC.

L'intégration crée une alerte TheHive. La création d'un incident nécessite ensuite une action de l'analyste.

### 5. Réponse active — Active Response

Wazuh peut déclencher une réponse active lorsqu'une règle sélectionnée est atteinte.

Dans ce laboratoire, le mécanisme étudié utilise :

- `firewall-drop`
- `iptables`
- Une durée de blocage temporaire de 180 secondes

L'objectif est de bloquer temporairement une adresse IP source identifiée par une règle de sécurité.

La réponse active doit être configurée et vérifiée sur l'agent concerné. Une alerte Wazuh seule ne prouve pas que le blocage a été exécuté.

## 📂 Structure du dépôt

```text
soc-wazuh-thehive-lab/
│
├── README.md
│
├── wazuh-config/
│   ├── local_rules.xml
│   └── ossec.conf
│
├── suricata-config/
│   ├── suricata.yaml
│   └── local.rules
│
├── integrations/
│   ├── custom-thehive.py
│   └── custom-thehive
│
├── scripts/
│   ├── install_wazuh.sh
│   └── test_attacks.sh
│
├── docker/
│   └── docker-compose.yml
│
├── docs/
│   └── architecture.md
│
└── screenshots/
    ├── wazuh-dashboard.png
    ├── fim-alert.png
    ├── suricata-alert.png
    └── thehive-alert.png
```

*Cette arborescence représente l'organisation recommandée du dépôt. Ne conserve que les fichiers réellement présents et fonctionnels dans ton projet.*

## 🚀 Installation et déploiement

### Prérequis

- VirtualBox.
- Trois machines virtuelles Ubuntu Server.
- Connexion réseau entre les trois machines.
- Docker et Docker Compose sur VM3.
- Python 3 et les dépendances nécessaires à l'intégration.
- Droits administrateur pour installer et configurer les services.

### 1. Cloner le dépôt

```bash
git clone https://github.com/emna401/soc-wazuh-thehive-lab.git

cd soc-wazuh-thehive-lab
```

### 2. Déployer TheHive et Cortex

Sur VM3, depuis le répertoire contenant le fichier Compose :

```bash
docker compose up -d
```

Vérifier les conteneurs :

```bash
docker compose ps
```

Consulter les journaux :

```bash
docker compose logs -f
```

Les images, versions et paramètres du fichier Compose doivent être compatibles avec la version de TheHive et de Cortex utilisée.

### 3. Configurer Wazuh

Sur VM2 :

- Installer Wazuh Manager, Indexer et Dashboard.
- Ajouter les règles personnalisées dans `local_rules.xml`.
- Configurer l'intégration avec TheHive.
- Vérifier la syntaxe et le chargement des règles.

Exemple de vérification :

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

### 4. Configurer l'agent Wazuh et Suricata

Sur VM1 :

- Installer et enregistrer l'agent Wazuh.
- Configurer la surveillance FIM.
- Activer la collecte des journaux Apache.
- Configurer la collecte de `eve.json`.
- Installer Suricata et charger les règles locales.

Valider la configuration Suricata :

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

### 5. Configurer l'intégration TheHive

Renseigner l'adresse du serveur TheHive et la clé API à l'aide d'un mécanisme sécurisé de gestion des secrets.

Ne pas intégrer de clé API directement dans le code source ou dans un fichier suivi par Git.

Tester d'abord le script d'intégration indépendamment de Wazuh, puis vérifier la transmission d'une alerte réelle.

## 🧪 Scénarios de validation

Les tests sont réalisés dans un environnement isolé et autorisé, en utilisant DVWA comme application de laboratoire.

| Scénario | Action de test | Preuve à collecter |
|---|---|---|
| FIM | Modification contrôlée d'un fichier surveillé | Alerte d'intégrité dans Wazuh |
| XSS | Soumission d'une entrée de test dans DVWA | Requête Apache et alerte correspondante |
| SQL Injection | Requête de test dans DVWA | Journal Apache et règle déclenchée |
| Path Traversal | Requête de test dans DVWA | Journal Apache et alerte correspondante |
| ICMP | Envoi d'un nombre limité de requêtes ICMP | Alerte Suricata dans `eve.json` |
| Force brute | Tentatives de connexion contrôlées | Alerte de corrélation Wazuh |
| Active Response | Déclenchement d'une règle sélectionnée | Journal Active Response et vérification du pare-feu |
| Intégration | Transmission d'une alerte Wazuh | Alerte visible dans TheHive |

**Important :** un scénario n'est considéré comme validé que lorsque les preuves correspondantes sont observées. La présence d'une requête dans un journal ne garantit pas qu'une alerte ou une réponse automatique ait été déclenchée.

## 📊 Résultats attendus

À l'issue d'une configuration et de tests réussis, le laboratoire doit permettre de démontrer :

- La collecte centralisée des événements d'une machine surveillée.
- La détection de modifications de fichiers avec Wazuh FIM.
- L'analyse des journaux Web et la détection de comportements suspects.
- La détection d'événements réseau avec Suricata.
- La transmission d'alertes sélectionnées vers TheHive.
- L'analyse d'observables avec Cortex lorsque les analyseurs nécessaires sont configurés.
- Le déclenchement et la vérification d'une réponse active sur l'agent concerné.

## 🔐 Sécurité et précautions

Ce projet est destiné à un environnement pédagogique et à des tests de sécurité autorisés.

- Ne jamais exposer DVWA directement sur Internet.
- Utiliser un réseau isolé pour les simulations.
- Ne jamais publier de mots de passe, clés API ou tokens.
- Ne pas versionner les fichiers `.env`, les identifiants ou les journaux contenant des données sensibles.
- Limiter les privilèges des comptes de service.
- Vérifier les règles de réponse active avant leur activation.
- Conserver un accès d'administration en cas de blocage réseau.
- Adapter les configurations aux versions réellement installées.

## 📚 Compétences développées

- Administration Linux et configuration réseau.
- Déploiement d'une infrastructure SOC virtualisée.
- SIEM et analyse des événements de sécurité.
- Surveillance de l'intégrité des fichiers (FIM).
- Détection d'intrusions réseau avec Suricata.
- Analyse des journaux Apache.
- Détection des attaques Web.
- Gestion des incidents avec TheHive.
- Analyse et enrichissement des observables avec Cortex.
- Automatisation avec Python et Bash.
- Configuration de mécanismes de réponse active.

## ⚠️ Limites du laboratoire

Ce laboratoire est une infrastructure pédagogique et ne constitue pas une architecture SOC de production.

Les performances dépendent des ressources de la machine hôte. Les règles personnalisées doivent être adaptées et testées selon les versions de Wazuh et Suricata. L'intégration TheHive et les analyseurs Cortex nécessitent une configuration et une validation spécifiques.

## 👩‍💻 Auteur

**Emna Daoud**

Étudiante en Master Professionnel Audit et Sécurité Informatique.

- GitHub : https://github.com/emna401
- LinkedIn : https://www.linkedin.com/in/daoud-emna/

---

<p align="center">
  <strong>🛡️ Building a Practical SOC for Security Monitoring, Detection and Incident Response</strong>
</p>
