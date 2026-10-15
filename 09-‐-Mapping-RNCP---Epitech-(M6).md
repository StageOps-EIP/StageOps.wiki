## 1. Objectif
Relier les travaux de l’équipe (M1 à M6) aux compétences visées dans le dossier **[C2]** :
- analyse
- justification technique
- performance
- sécurité
- éco-conception
- documentation / consolidation

> Ce mapping peut être ajusté au libellé exact RNCP de la promo si nécessaire.

---

## 2. Mapping global — Travaux → compétences

| Bloc / Compétence (RNCP/Epitech) | Travail réalisé | Preuve / livrable | Membre |
|---|---|---|---|
| Analyse des besoins et contraintes (C2) | Audit terrain, entretiens, observation, contraintes réelles | Audit fonctionnel (M5) | **M5** |
| Justification de choix frontend | Benchmark moteurs 3D (FPS, bundle, TTI, DX) | `BENCHMARK_REPORT.md` + captures | **M1** |
| Évaluation de performance backend | Benchmark RPS / latence / RAM / fiabilité | `RESULTS_SUMMARY.md` + graphes | **M4** |
| Conception orientée contraintes terrain | Synthèse offline-first / simplicité / robustesse | Dossier consolidé [C2] | **M5 + M6** |
| Sécurité applicative / gestion des risques | Threat modeling (corruption, fuite d’inventaire) | Audit Sécurité (M6) | **M6** |
| Éco-conception / GreenIT | Analyse bundle, TTI, ressources backend, stratégie delta sync | Audit GreenIT (M6) | **M6** |
| Documentation & consolidation technique | Structuration dossier final + Wiki GitHub | Wiki + dossier [C2] | **M6** |

---

## 3. Mapping détaillé par livrable (statut)

| Livrable | Compétence visée | Statut |
|---|---|---|
| Benchmark Frontend 3D (M1) | Comparer et justifier un choix technologique frontend | ✅ Fait |
| Benchmark Backend & Débit (M4) | Mesurer performance / fiabilité / scalabilité | ✅ Fait |
| Audit Fonctionnel & Méthodologie (M5) | Formaliser les besoins et contraintes réelles | ✅ Fait |
| Audit Sécurité (M6) | Identifier les menaces et définir des protections | ✅ Fait |
| Audit GreenIT (M6) | Évaluer la sobriété numérique et proposer des optimisations | ✅ Fait |
| Consolidation & Décision Finale (M6) | Argumenter une architecture cible cohérente | ✅ Fait |
| Benchmark Mobile (M2) | UX runtime / batterie / fluidité terrain | ⏳ Estimations rédigées, mesures sur appareils à réaliser |
| Benchmark Sync/DB (M3) | Synchronisation offline-first / conflits / fiabilité | ⏳ Protocole de validation PouchDB/CouchDB rédigé, mesures à réaliser |

---

## 4. Preuves associées (par membre)

### M1 — Frontend 3D
- Rapport `BENCHMARK_REPORT.md`
- Captures :
  - stress test FPS
  - bundle & TTI
  - comparatif DX React
  - conclusion

### M4 — Backend & Débit
- Rapport `RESULTS_SUMMARY.md`
- Captures :
  - throughput (RPS)
  - latences (moy / p95 / p99)
  - matrice de performance
  - taux d’échec
  - vue d’ensemble

### M5 — Audit fonctionnel
- Compte-rendu d’audit (entretiens, contraintes, état actuel/cible)

### M6 — Consolidation
- Audit Sécurité
- Audit GreenIT
- Dossier consolidé [C2]
- Structure du Wiki GitHub

---

## 5. Éléments à compléter avant rendu final [C2]
- [ ] Intégrer benchmark M2 (mobile)
- [ ] Intégrer benchmark M3 (sync / DB offline-first)
- [ ] Aligner le tableau avec le libellé exact RNCP fourni par l’école
- [ ] Ajouter les liens directs vers toutes les preuves (captures + rapports)

---

## 6. Conclusion
Le mapping montre que l’équipe couvre déjà les dimensions essentielles du dossier [C2] :
- **analyse**
- **benchmark comparatif**
- **sécurité**
- **éco-conception**
- **justification de choix techniques**

Les compléments M2 et M3 renforceront la partie “terrain mobile” et “offline-first” de manière décisive.