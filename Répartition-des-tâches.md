# Répartition des tâches et Responsabilités — StageOps

Cette page sert à documenter notre organisation pour le projet **StageOps**.

Elle définit :
- Les rôles de chacun
- Les responsabilités opérationnelles
- La cartographie des compétences critiques

---

## 1. Composition de l’équipe et Rôles

| Prénom     | Rôle Principal        | Responsabilité majeure |
|------------|----------------------|------------------------|
| Josselino  | Backend | Conception API Go Fiber, orchestration CouchDB, gestion de la réplication serveur |
| Hugo       | Web-3D | Développement moteur Three.js, Dashboard Cockpit 3D |
| Erwan      | Mobile | Application React Native, moteur local PouchDB |
| Illan      | Frontend Developer   | UI/UX du jumeau numérique, conformité accessibilité WCAG |
| Mathieu    | DevOps | CI/CD GitHub Actions, déploiement Cloud |
| Quentin    | Lead QA & Sécurité | Threat Modeling, chiffrement AES-256, validation sécurité |

---

## 2. Matrice des Compétences Techniques

Cette matrice identifie les référents par domaine technologique critique.

| Domaine Technique       | Référent(s)                  | Points Forts |
|-------------------------|-----------------------------|--------------|
| Architecture Cloud      | Josselino & Mathieu | Maîtrise Docker, Go Fiber, scalabilité |
| Rendu 3D (WebGL)        | Hugo & Illan | Rendu 60 FPS, optimisation bundle Three.js (168 kB) |
| Synchronisation Offline | Erwan & Josselino | Expertise réplication CouchDB / PouchDB |
| QA & Sécurité           | Quentin & Hugo | Threat Modeling, sécurisation des données au repos |

---

## 3. Attribution par Dépôt — Stratégie Polyrepo

Afin de garantir l’indépendance des développements, nous sommes répartis sur les 5 dépôts Git du projet :

| Dépôt                    | Responsable Principal | Support |
|--------------------------|----------------------|----------|
| stageops-backend         | Josselino            | Mathieu |
| stageops-web-app         | Hugo                 | Illan |
| stageops-mobile-app      | Erwan                | Quentin |
| stageops-devops          | Mathieu              | Josselino |
| stageops-documentation   | Illan                | Équipe complète |

---

