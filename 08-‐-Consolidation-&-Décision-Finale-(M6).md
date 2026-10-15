## 1. Objectif
Consolider les résultats :
- Audit fonctionnel (M5)
- Benchmarks techniques (M1, M4)
- Audit sécurité (M6)
- Audit GreenIT (M6)

… pour produire une **décision technique cohérente** avec les contraintes réelles de StageOps.

---

## 2. Récapitulatif des constats consolidés

### 2.1 Contrainte métier / terrain (M5)
Le terrain impose :
- simplicité d’usage
- robustesse
- mode offline
- faible dépendance réseau
- continuité de service en conditions dégradées

👉 Une solution trop complexe ou trop “réseau-dépendante” sera rejetée.

---

### 2.2 Contrainte performance frontend (M1)
Le benchmark 3D web montre :
- **Three.js** meilleur en FPS brut
- **Three.js** meilleur en bundle / TTI
- **R3F** meilleur en DX React

👉 Pour un frontend web interactif (3D si nécessaire), **Three.js + R3F** est le choix par défaut.

---

### 2.3 Contrainte performance backend (M4)
Le benchmark backend montre :
- **Go Fiber** meilleur compromis latence / RAM à charge égale (le test n'a pas mesuré la capacité maximale)
- **Rust** excellent en perf pure
- **Fastify** meilleur choix Node
- **Express** moins favorable sur latence + RAM

👉 Pour l’API multi-théâtres, **Go Fiber** est recommandé.

---

### 2.4 Contrainte sécurité (M6)
Risques structurants :
- **corruption de données** (sync offline)
- **fuite d’inventaire** (appareils, exports, RBAC)

👉 Sécurité à prioriser sur :
- sync fiable
- RBAC
- chiffrement local
- traçabilité

---

### 2.5 Contrainte GreenIT (M6)
Leviers majeurs :
- frontend léger
- backend efficient
- **sync delta** (levier n°1)

👉 La sobriété est alignée avec la performance et la robustesse terrain.

---

## 3. Décision technique recommandée (état actuel)

## 3.1 Backend
✅ **Go Fiber**

**Pourquoi**
- débit suffisant à la charge testée (~1 170 RPS, 0 % d'échec)
- faible latence
- faible RAM
- bon alignement GreenIT
- bon compromis perf / maintenabilité

**Alternative**
- Rust Actix/Axum si expertise disponible et priorité perf extrême

---

## 3.2 Frontend 3D (si fonctionnalité 3D retenue)
✅ **Three.js + React Three Fiber**

**Pourquoi**
- meilleur bundle / TTI
- meilleur FPS en rendu pur
- meilleur écosystème React
- bonne maintenabilité frontend moderne

**Exception**
- Babylon.js si besoin fort de moteur de jeu complet (LOD, physics, XR, culling natif)

---

## 3.3 Base de données & synchronisation
✅ **CouchDB** (serveur) + **PouchDB** (local Web et Mobile)

**Pourquoi**
- réplication native entre la base locale et la base serveur
- fonctionnement hors ligne complet sur chaque appareil
- CouchDB déjà utilisé par l'API Go

**État** : CouchDB est en place côté serveur ; PouchDB et la réplication restent à implémenter, et le benchmark M3 doit encore valider ce choix par des mesures. Voir [Migration PouchDB / CouchDB](https://github.com/StageOps-EIP/StageOps/wiki/Migration-PouchDB-CouchDB).

---

## 3.4 Architecture produit
✅ **Offline-first obligatoire**  
✅ **Synchronisation par deltas** (réplication PouchDB / CouchDB)  
✅ **Idempotence + gestion des conflits** (révisions CouchDB + règles métier)  
✅ **UI simple / non intrusive** (conforme audit M5)

---

## 4. Risques résiduels à surveiller

### Risque 1 — Acceptabilité terrain
- **Cause** : interface trop complexe / trop de friction
- **Réponse** : UX simple, tests utilisateurs, mode offline réel

### Risque 2 — Corruption de données sync
- **Cause** : conflits mal gérés
- **Réponse** : versionnage, idempotence, audit log, tests de merge

### Risque 3 — Fuite d’inventaire
- **Cause** : appareil perdu / exports non contrôlés / RBAC faible
- **Réponse** : chiffrement local, RBAC, logs d’export

### Risque 4 — Surcharge réseau / payloads
- **Cause** : full sync / médias lourds
- **Réponse** : deltas, compression, upload différé

---

## 5. Roadmap de mise en œuvre (priorisée)

### Phase 1 — Fondation (P0)
- API Go Fiber (squelette + auth)
- Réplication PouchDB ↔ CouchDB authentifiée par l'API Go (voir [Migration PouchDB / CouchDB](https://github.com/StageOps-EIP/StageOps/wiki/Migration-PouchDB-CouchDB))
- RBAC de base
- Journal d’audit
- Chiffrement local mobile/tablette

### Phase 2 — Fiabilisation
- Gestion de conflits (UI + règles métier)
- Monitoring latence / p95 / erreurs
- Budgets frontend (bundle, TTI)
- Politique exports et logs

### Phase 3 — Optimisation
- Mesures EcoIndex sur écrans clés
- Optimisation médias / uploads
- Tests de charge multi-théâtres plus réalistes
- Pentest / revue sécurité externe

---

## 6. Conclusion finale
Le projet StageOps doit être conçu comme un **outil terrain fiable**, pas seulement comme une application “techniquement performante”.

La meilleure direction consolidée à ce stade est :
- **Backend : Go Fiber**
- **Frontend 3D : Three.js + R3F**
- **Données : CouchDB + PouchDB**
- **Architecture : offline-first + delta sync**
- **Sécurité : centrée sur sync, RBAC, chiffrement local**
- **GreenIT : bundle léger + backend efficient + transferts minimisés**