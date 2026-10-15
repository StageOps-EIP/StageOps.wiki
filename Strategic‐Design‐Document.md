#  Dossier de Conception Stratégique — StageOps  
## Digitalisation de l’Exploitation Scénique

Le projet **StageOps** vise à transformer la régie technique du spectacle vivant — aujourd'hui dépendante de processus manuels et fragmentés — en un centre de pilotage centralisé basé sur un **jumeau numérique**.

Ce document constitue l’audit complet requis pour la validation des jalons :

- Needs  
- Context  
- Architecture  
- Costing  
- Impacts  

---

# 1. Étape Needs & Scope (Validation du Besoin)

## 1.1 Justification par la donnée

L'industrie du spectacle vivant représente un marché mondial estimé à **535,4 milliards de dollars en 2025**, avec une croissance annuelle moyenne de **5,4 %**.

Cependant :

- La gestion d’actifs critiques (consoles, projecteurs à 10 000 €, racks, structures) repose majoritairement sur des tableurs Excel.
- Des audits d’ingénierie révèlent que **88 % à 91 % des fichiers contiennent des erreurs humaines**.
- Ces erreurs entraînent :
  - Pannes en direct évitables  
  - Retards de montage  
  - Stress opérationnel élevé  
  - Surcoûts logistiques  

**Problème identifié : absence de source de vérité centralisée et fiable.**

---

## 1.2 Personas & Inclusion

### Jean (45 ans) — Régisseur Général

- Responsable de parcs matériels de plusieurs millions d’euros.
- Besoin prioritaire : fiabilité de l'information.
- Objectif : réduction de la charge mentale en période de montage ou de direct.

### Mila (26 ans) — Technicienne de plateau

- Travaille en environnement sombre ou contraint.
- Besoin d’un outil mobile utilisable :
  - En faible luminosité  
  - En zone blanche (sous-sol, structures métalliques)

---

## 1.3 Stratégie d’inclusion

StageOps intègre :

- Dark Mode natif
- Conformité aux normes WCAG
- Optimisation batterie mobile

Objectifs :

- Préserver l’acuité visuelle
- Réduire la fatigue
- Garantir l’accessibilité universelle

---

# 2. Étape Context & Audit (État de l’Art & Benchmark)

## 2.1 Benchmark Marché

| Solution | Positionnement | Limite |
|-----------|---------------|--------|
| Rentman | Logistique de location | Pas de gestion spatiale interactive |
| Orfeo | RH / Administration | Pas de visualisation temps réel |

**Différenciation StageOps : gestion spatiale interactive via jumeau numérique 3D.**

---

## 2.2 Analyse technique — Rendu 3D

| Technologie | Taille Bundle | Avantage |
|-------------|---------------|----------|
| Three.js | 168,4 kB | Léger, performant |
| Babylon.js | 1,4 MB | Plus lourd |

Choix : **Three.js**  
Objectif : garantir un temps de chargement optimal sur les réseaux de théâtre.

---

## 2.3 Contraintes Légales & Sécurité

### RGPD

- Données sensibles hébergées sur un Cloud souverain français.

### Sécurité

- TLS 1.3 (imposé par le reverse proxy Caddy du déploiement backend)
- Détection des modifications concurrentes par les révisions CouchDB ; résolution applicative, par règle métier selon le type de document
- Intégrité de la synchronisation asynchrone à valider par le protocole M3

> État au 15/10/2026 : la réplication PouchDB ↔ CouchDB n'est pas encore implémentée. Voir [Migration PouchDB / CouchDB](https://github.com/StageOps-EIP/StageOps/wiki/Migration-PouchDB-CouchDB).

---

# 3. Architecture Système (Modèle C4 — Level 2)

StageOps repose sur une architecture **microservices organisée en Polyrepo**, garantissant l’indépendance des déploiements et la scalabilité horizontale.

## 3.1 Composants principaux

| Composant | Technologie | Rôle |
|------------|------------|------|
| Frontend Web | React + Three.js + PouchDB | Cockpit 3D pour la planification & base locale |
| Frontend Mobile | React Native + PouchDB | Vue terrain 2D & base locale embarquée |
| Backend API | Go Fiber | Orchestration haute performance |
| Source de vérité | CouchDB | Réplication native vers les clients Web et Mobile |

> PouchDB est la base locale cible. État actuel : `localStorage` côté Web, prototype SQLite côté Mobile. Voir [Migration PouchDB / CouchDB](https://github.com/StageOps-EIP/StageOps/wiki/Migration-PouchDB-CouchDB).

## 3.2 Performance

Mesures du [benchmark M4](https://github.com/StageOps-EIP/StageOps/wiki/05-%E2%80%90-Benchmark-Backend-&-D%C3%A9bit-(M4)), conteneur limité à 2 vCPU et 512 MB :

- environ **1 170 requêtes par seconde** soutenues sans aucun échec ;
- latence moyenne de **0,28 ms** et P95 de **0,52 ms** ;
- environ **205 MB** de RAM.

La charge du test était la même pour tous les frameworks : la capacité maximale du backend n'a pas encore été mesurée.

- Scalabilité horizontale
- Indépendance des services

---

# 4. Mise en place technique du projet

## 4.1 Stratégie de Versioning et Collaboration (Polyrepo)

L’équipe utilise une structure en dépôts isolés pour permettre à chaque développeur de travailler sur son service sans bloquer le flux global.

### Principes

- Indépendance logicielle
- Décorrélation moteur 3D / logique de synchronisation

### Workflow

- Git Flow (branches `feature/`)
- Pull Requests obligatoires
- Validation par un pair (Bloc 5 RNCP)
- Conventional Commits
- Génération automatique des changelogs

---

## 4.2 Environnement de Développement Unifié (Docker)

### Docker Compose

Fichier racine instanciant :

- API Go
- CouchDB
- Services frontend

Objectif : parité développement / production.

### CI/CD (GitHub Actions)

- Tests unitaires automatisés
- Vérification Coding Style
- Sécurisation de la branche `develop`

---

## 4.3 Provisioning Infrastructure Cloud (VPS & TCO)

### Dimensionnement serveur

- 4 vCPU  
- 8 GB RAM  
- 160 GB NVMe  
- Capacité estimée : 1000 utilisateurs SaaS  

Fournisseurs envisagés :

- DigitalOcean  
- Kamatera  

> À arbitrer : DigitalOcean et Kamatera ne sont pas des hébergeurs français. Si l'exigence de cloud souverain français (section 2.3) est maintenue, le fournisseur retenu doit la respecter.

### Backups

- Stockage objet compatible S3
- Politique de rétention : 30 jours

---

## 4.4 Moteur de Synchronisation et Résilience (Offline-First)

### Mode "Bunker"

Réplication bidirectionnelle :

```js
localDB.sync(remoteDB, { live: true, retry: true })
```

Cible, non implémentée au 15/10/2026 : voir [Migration PouchDB / CouchDB](https://github.com/StageOps-EIP/StageOps/wiki/Migration-PouchDB-CouchDB).

### Conflits

- CouchDB détecte les modifications concurrentes grâce aux révisions de chaque document.
- Un gagnant déterministe est choisi ; les versions perdantes restent disponibles dans `_conflicts`.
- La résolution est applicative : une règle métier par type de document, à définir et à tester. Ce n'est pas un mécanisme CRDT.

### GreenIT — Delta Sync

- Synchronisation différentielle : la réplication reprend depuis le dernier point de contrôle et n'envoie que les révisions manquantes
- Réduction estimée de 60 % de la bande passante (estimation, à mesurer avec le protocole M3)

---

## 4.5 Initialisation du Rendu Spatial (Jumeau Numérique)

### Digital Shadow

Modèle JSON liant UUID et coordonnées cartésiennes :

```json
{
  "uuid": "asset-id",
  "x": 12.4,
  "y": 3.8,
  "z": 1.2
}
```

### Mise à jour Temps Réel

- Utilisation du Changes Feed CouchDB
- Push instantané vers cockpit 3D

---

# 5. Étape Costing & Impacts (Analyse des Risques)

## 5.1 Analyse Budgétaire

### CAPEX

| Poste | Estimation |
|--------|------------|
| Setup infrastructure | |
| Matériel de test | |
| Licences Apple / Google | |
| **Total estimé** | **~1 500 €** |

### OPEX

| Poste | Coût estimé |
|--------|------------|
| VPS | |
| Monitoring | |
| Backups S3 | |
| **Total mensuel (~1000 utilisateurs)** | **~120 € / mois** |

---

## 5.2 Matrice des Risques 5x5

| Risque | Criticité | Mitigation |
|---------|-----------|------------|
| Corruption après déconnexion prolongée | 10 | Détection des conflits par révisions CouchDB + règles de résolution métier + tests d’intégration + accompagnement utilisateurs |

---

## 5.3 GreenIT & Résilience

L’Offline-First est une stratégie de continuité :

- Zéro arrêt de service pendant les directs
- Optimisation bundle frontend : Three.js pèse ~168 kB gzippé sur la scène de benchmark M1 ; le build Web réel produit une entrée de 292 Ko et un chunk 3D chargé à la demande de 986 Ko (minifiés, non gzippés, [Architecture Web](https://github.com/StageOps-EIP/StageOps/wiki/Architecture-Web)). Le poids de la 3D reste une dette.
- Synchronisation différentielle
- Réduction de l’empreinte réseau

---

# Conclusion

StageOps transforme la régie technique en un **centre de pilotage numérique intelligent**, grâce à :

- Une source de vérité unique
- Une architecture résiliente
- Une synchronisation offline robuste
- Une optimisation GreenIT
- Une scalabilité SaaS maîtrisée