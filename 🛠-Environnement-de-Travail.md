1. Objectif

L’environnement de travail de StageOps est conçu pour garantir :

Un développement parallèle efficace (polyrepo)

Une architecture résiliente Offline-First

Une performance graphique optimale (60 FPS en 3D)

Une synchronisation sans perte de données

Une intégration rapide de nouveaux membres

2. Environnement Matériel
Configuration minimale recommandée

Processeur : Intel i5 / Ryzen 5 ou supérieur

RAM : 16 Go (recommandé pour Docker + émulateur mobile)

Stockage : 20 Go libres minimum

Carte graphique compatible WebGL

Matériel de test

Smartphone Android (Android 12+)

iPhone (iOS 16+)

Routeur local pour simulation de coupure réseau

Mode avion pour tests Offline-First

3. Environnement Logiciel
Systèmes d’exploitation supportés

Windows 11

macOS Ventura+

Ubuntu 22.04 LTS

4. Stack Technique
Frontend Web

React

Three.js

Vite (build tool)

Objectif :

Bundle < 200 kB (gzipped)

Maintien de 60 FPS avec jusqu’à 500 objets 3D

Application Mobile

React Native

Fonction :

Consultation du plan 2D

Scan QR Code

Gestion des incidents

Fonctionnement Offline-First

Backend

Go (API REST)

Rôle :

Orchestration des services

Validation des données

Gestion des rapports

Base de données & Synchronisation

PouchDB (base locale sur Web et Mobile)

CouchDB (serveur central)

Fonctionnement :

Mode Offline complet

Synchronisation bidirectionnelle automatique

Réplication des deltas uniquement

Objectif : 0 % de perte de données

Conteneurisation

Docker

Docker Compose

Chaque service est isolé :

API

Base CouchDB

Frontend Web

Architecture en polyrepo Git :

repo-frontend-web

repo-mobile

repo-api-go

repo-database-config

5. Gestion de Version

Git

Hébergement sur GitHub

Stratégie de branches

main → version stable

develop → intégration continue

feature/* → nouvelles fonctionnalités

hotfix/* → correctifs urgents

Pull Request obligatoire avant merge avec :

Relecture par au moins 1 membre

Validation des tests

Build fonctionnel

6. Procédure d’Installation
1. Clonage des repositories
git clone <repo-frontend-web>
git clone <repo-api-go>
2. Lancement via Docker
docker-compose up --build

Services disponibles :

API → http://localhost:8080

CouchDB → http://localhost:5984

Frontend → http://localhost:5173

3. Variables d’environnement (.env)

Exemple :

COUCHDB_URL=http://admin:password@localhost:5984
API_PORT=8080
REPLICATION_MODE=live
7. Normes & Bonnes Pratiques

ESLint + Prettier pour le formatage

Convention de nommage en anglais

Code review obligatoire

Tests unitaires pour les fonctions critiques

Tests de synchronisation simulée

8. Procédure de Test Offline-First

Lancer l’application

Activer le mode avion

Modifier l’état d’un équipement

Désactiver le mode avion

Vérifier la synchronisation automatique

9. Répartition Technique (Équipe de 6)

Développeur Frontend 3D

Développeur Mobile

Développeur Backend Go

Responsable Data & Synchronisation

DevOps & Docker

QA & Performance

10. Conclusion

L’environnement de travail de StageOps est structuré pour :

Garantir la résilience réseau (Offline-First)

Assurer des performances graphiques élevées

Éviter toute perte de données

Permettre un développement collaboratif clair et organisé