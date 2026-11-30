# StageOps — Wiki Audit & Benchmarks

## Objectif
Ce wiki centralise les résultats d’audit et de benchmark du projet **StageOps** (contexte multi-théâtres), afin de justifier les choix techniques et méthodologiques dans le dossier **[C2]**.

## Vue d’ensemble
Le projet StageOps répond à un besoin terrain de gestion technique (inventaire, incidents, coordination), dans un environnement contraint :
- zones blanches / réseau instable
- murs épais / locaux techniques
- pratiques fortement basées sur le papier et l’oral
- besoin de simplicité et de fiabilité

Le wiki regroupe :
- **Documentation des fonctionnalités livrées**
- **Méthodologie et traçabilité du développement**
- **Direction artistique (identité visuelle Rideau Rubis)**
- **Maquettes Figma (site vitrine, application web et mobile, iconographie)**
- **Infrastructure d'hébergement (benchmark VPS)**
- **Audit fonctionnel (M5)**
- **Benchmarks techniques (M1, M2, M3, M4)**
- **Audit Sécurité (M6)**
- **Audit GreenIT (M6)**
- **Consolidation & Mapping RNCP (M6)**

---

## Navigation
- [Architecture Web et règles de contribution](https://github.com/StageOps-EIP/StageOps/wiki/Architecture-Web)
- [Migration PouchDB / CouchDB — état réel et plan](https://github.com/StageOps-EIP/StageOps/wiki/Migration-PouchDB-CouchDB)
- [Direction artistique — Rideau Rubis](https://github.com/StageOps-EIP/StageOps/wiki/Direction-artistique)
- [Maquettes Figma — site vitrine et produit](https://github.com/StageOps-EIP/StageOps/wiki/Maquettes-Figma)
- [Benchmark VPS OVHcloud — hébergement du backend](https://github.com/StageOps-EIP/StageOps/wiki/Benchmark-VPS-OVHcloud)
- [Feature Web - Refonte Rideau](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Refonte-Rideau)
- [Décisions UX et accessibilité Web — historique versionné](https://github.com/StageOps-EIP/StageOps/wiki/Decisions-UX-et-accessibilite-Web)
- [Feature Web - Gestion cohérente des incidents](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Gestion-coh%C3%A9rente-des-incidents)
- [Feature Web - Export CSV opérationnel](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Export-CSV-operationnel)
- [Tests utilisateurs Web — protocole du round 1, versions V0 / V1](https://github.com/StageOps-EIP/StageOps/wiki/Tests-utilisateurs-Web)
- [Feature Web - Architecture de la scène 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Architecture-de-la-scene-3D)
- [Feature Web - Conduite 3D (prévisualisation)](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Conduite-3D)
- [Feature Web - Rendu 3D : performances, réalisme et qualité adaptative](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Rendu-3D)
- [Corrections de review du rendu 3D](https://github.com/StageOps-EIP/StageOps/wiki/Corrections-rendu-3D)
- [Journal de bord](https://github.com/StageOps-EIP/StageOps/wiki/Journal-de-bord)
- [Recherche utilisateurs et prospection métier](https://github.com/StageOps-EIP/StageOps/wiki/Recherche-utilisateurs-et-prospection)
- [Audit interne des parcours Web — 23 novembre 2026](https://github.com/StageOps-EIP/StageOps/wiki/Audit-parcours-Web-2026-11-23)
- [Méthodologie de travail](https://github.com/StageOps-EIP/StageOps/blob/main/METHODOLOGIE_PROJET.md)
- [01 - Audit Fonctionnel (M5)](https://github.com/StageOps-EIP/StageOps/wiki/01-%E2%80%90-Audit-Fonctionnel-(M5))
- [02 - Benchmark Frontend 3D (M1)](https://github.com/StageOps-EIP/StageOps/wiki/02-%E2%80%90-Benchmark-Frontend-3D-(M1))
- [03 - Benchmark Mobile Runtime & UX (M2)](https://github.com/StageOps-EIP/StageOps/wiki/03-%E2%80%90-Benchmark-Mobile-Runtime-&-UX-(M2))
- [04 - Benchmark Sync & Base Offline-First (M3)](https://github.com/StageOps-EIP/StageOps/wiki/04-%E2%80%90-Benchmark-Sync-&-Base-Offline%E2%80%90First-(M3))
- [05 - Benchmark Backend & Débit (M4)](https://github.com/StageOps-EIP/StageOps/wiki/05-%E2%80%90-Benchmark-Backend-&-D%C3%A9bit-(M4))
- [06 - Audit Sécurité (M6)](https://github.com/StageOps-EIP/StageOps/wiki/06-%E2%80%90-Audit-S%C3%A9curit%C3%A9-(M6))
- [07 - Audit GreenIT (M6)](https://github.com/StageOps-EIP/StageOps/wiki/07-%E2%80%90-Audit-GreenIT-(M6))
- [08 - Consolidation & Décision Finale (M6)](https://github.com/StageOps-EIP/StageOps/wiki/08-%E2%80%90-Consolidation-&-D%C3%A9cision-Finale-(M6))
- [09 - Mapping RNCP / Epitech (M6)](https://github.com/StageOps-EIP/StageOps/wiki/09-%E2%80%90-Mapping-RNCP---Epitech-(M6))
- [10 - Annexes & Preuves](https://github.com/StageOps-EIP/StageOps/wiki/10-%E2%80%90-Annexes-&-Preuves)

---

## Décision finale (synthèse)
### Stack recommandée (à ce stade)
- **Backend API** : **Go Fiber** (meilleur compromis latence / RAM à charge égale)
- **3D Web (si nécessaire)** : **Three.js + React Three Fiber**
- **Données** : **CouchDB** (serveur) + **PouchDB** (local Web et Mobile) — réplication en cours de mise en place, voir [Migration PouchDB / CouchDB](https://github.com/StageOps-EIP/StageOps/wiki/Migration-PouchDB-CouchDB)
- **Architecture produit** : **Offline-first**, sync par **deltas**, sécurité renforcée (RBAC + chiffrement local + traçabilité)

---

## Statut des contributions
- ✅ M1 (Frontend 3D) : benchmark reçu et consolidé
- ⏳ M2 (Mobile Runtime/UX) : estimations rédigées, mesures sur appareils à réaliser
- ⏳ M3 (Sync/DB Offline-first) : protocole de validation PouchDB/CouchDB rédigé, mesures à réaliser
- ✅ M4 (Backend & débit) : benchmark reçu et consolidé
- ✅ M5 (Audit fonctionnel) : audit reçu et consolidé
- ✅ M6 (Sécurité / GreenIT / Consolidation) : rédigé ; état d'implémentation des mesures P0 suivi dans l'audit sécurité

---

## Contexte dossier [C2]
Ce wiki constitue la base de preuve et de justification du **dossier final d’audit consolidé [C2]**.
