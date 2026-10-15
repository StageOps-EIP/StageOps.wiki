
## 1. Objectif

L’environnement de travail de **StageOps** est conçu pour garantir :

- Un développement parallèle efficace (polyrepo)
- Une architecture résiliente *Offline-First*
- Une performance graphique optimale (60 FPS en 3D)
- Une synchronisation sans perte de données
- Une intégration rapide de nouveaux membres

---

## 2. Environnement Matériel

### Configuration minimale recommandée

- Processeur : Intel i5 / Ryzen 5 ou supérieur  
- RAM : 16 Go (recommandé pour Docker + émulateur mobile)  
- Stockage : 20 Go libres minimum  
- Carte graphique compatible WebGL  

### Matériel de test

- Smartphone Android (Android 12+)  
- iPhone (iOS 16+)  
- Routeur local pour simulation de coupure réseau  
- Mode avion pour tests Offline-First  

---

## 3. Environnement Logiciel

### Systèmes d’exploitation supportés

- Windows 11  
- macOS Ventura+  
- Ubuntu 22.04 LTS  

### 3.1 Éditeur / IDE

- **Visual Studio Code** pour le développement Web et Mobile  
- **IntelliJ IDEA / GoLand** pour le backend Go (optionnel selon le développeur)  

#### Extensions VSCode recommandées

- ESLint  
- Prettier  
- Docker  
- PouchDB Snippets

---

## 4. Stack Technique

### Frontend Web

- React  
- Three.js  
- Vite (build tool)

Objectifs techniques :

- Bundle < 200 kB (gzipped)  
- Maintien de 60 FPS avec jusqu’à 500 objets 3D  

Mesure actuelle : entrée JS de 292 Ko et chunk 3D chargé à la demande de 986 Ko (minifiés, non gzippés). L’objectif de bundle n’est pas encore atteint pour la 3D ; voir [Architecture Web](https://github.com/StageOps-EIP/StageOps/wiki/Architecture-Web).

---

### Application Mobile

- React Native  

Fonctionnalités principales :

- Consultation du plan 2D  
- Scan QR Code  
- Gestion des incidents  
- Fonctionnement Offline-First  

---

### Backend

- Go (API REST)

Rôle :

- Orchestration des services  
- Validation des données  
- Génération de rapports  

---

### Base de données & Synchronisation

- PouchDB (base locale Web & Mobile)  
- CouchDB (serveur central)  

Fonctionnement :

- Mode Offline complet  
- Synchronisation bidirectionnelle automatique  
- Réplication des deltas uniquement  
- Objectif : 0 % de perte de données  

État actuel : CouchDB est utilisé par l’API ; côté clients, le Web stocke en `localStorage` et le mobile dans un prototype SQLite. La réplication PouchDB n’est pas encore en place. Voir [Migration PouchDB / CouchDB](https://github.com/StageOps-EIP/StageOps/wiki/Migration-PouchDB-CouchDB).

---

### Conteneurisation

- Docker  
- Docker Compose  

Services isolés :

- API  
- Base CouchDB  
- Frontend Web  

Architecture en polyrepo Git :

- repo-frontend-web  
- repo-mobile  
- repo-api-go  
- repo-database-config  

---

## 5. Gestion de Version

- Git  
- Hébergement sur GitHub  

### Stratégie de branches

- `main` → version stable  
- `develop` → intégration continue  
- `feature/*` → nouvelles fonctionnalités  
- `hotfix/*` → correctifs urgents  

Pull Request obligatoire avant merge avec :

- Relecture par au moins 1 membre  
- Validation des tests  
- Build fonctionnel  

---

## 6. Procédure d’Installation

### 1. Clonage des repositories

```bash
git clone <repo-frontend-web>
git clone <repo-api-go>
```
## 7. Lancement via Docker

Le projet est conteneurisé afin de garantir une installation reproductible sur tous les environnements.

### Lancement des services

```bash
docker-compose up --build
```

 
### Services disponibles une fois les conteneurs démarrés :

API → http://localhost:8080

CouchDB → http://localhost:5984

Frontend Web → http://localhost:5173

## 8. Variables d’environnement (.env)

```bash
COUCHDB_URL=http://admin:password@localhost:5984
API_PORT=8080
REPLICATION_MODE=live
```
## 9. Normes & Bonnes Pratiques

ESLint + Prettier pour le formatage automatique

Convention de nommage en anglais

Code review obligatoire avant merge

Tests unitaires pour les fonctions critiques

Tests de synchronisation simulée (multi-terminaux)

## 10. Procédure de Test Offline-First

### Lancer l’application

### Activer le mode avion

### Modifier l’état d’un équipement

### Désactiver le mode avion

### Vérifier la synchronisation automatique vers le serveur

Objectif : garantir l’intégrité des données même après 1h de déconnexion.

