## 1. Objectif
Centraliser les preuves (captures, rapports, extraits) utilisées dans le dossier [C2] et les pages du wiki.

---

## 2. Benchmarks Backend (M4) — Preuves

### Rapports
- `RESULTS_SUMMARY.md` (récapitulatif benchmark backend)

### Captures attendues
- Comparaison du débit (throughput)
- Comparaison des latences (moy, P95, P99)
- Matrice de performance
- Taux d’échec
- Vue d’ensemble complète

### Fichiers (exemple de noms)
- `throughput_comparison.png`
- `latency_comparison.png`
- `performance_matrix.png`
- `failure_rate.png`
- `comprehensive_comparison.png`

> Placez-les par exemple dans : `docs/images/m4/`

---

## 3. Benchmark Frontend 3D (M1) — Preuves

### Rapports
- `BENCHMARK_REPORT.md` (rapport benchmark Three.js / Babylon.js / PlayCanvas)

### Captures attendues
- Stress test interactif (instances / FPS / draw calls)
- Graphiques FPS WebGL2 / WebGPU
- Analyse par moteur
- Bundle & TTI
- Comparaison DX React
- Conclusion & recommandations

### Fichiers (exemple de noms)
- `m1-stress-test.png`
- `m1-fps-webgl-webgpu.png`
- `m1-analyse-moteur.png`
- `m1-bundle-tti.png`
- `m1-react-dx.png`
- `m1-conclusion.png`

> Placez-les par exemple dans : `docs/images/m1/`

---

## 4. Audit Fonctionnel (M5) — Preuves
### Documents
- Notes d’entretien anonymisées
- Questionnaire d’entretien
- Synthèse des observations terrain

### Éléments utiles
- Compte-rendu théâtre / régisseur (anonymisé)
- Contraintes environnementales observées
- Tableau état actuel vs état cible

---

## 5. Audit Sécurité (M6) — Preuves
### Éléments de preuve attendus (techniques)
- Diagramme du flux de synchronisation (si disponible)
- Exemples de schémas de payload sync (batch, cursor)
- Checklist sécurité validée

### Éléments de preuve attendus (organisation)
- Matrice des rôles (RBAC)
- Politique d’export (draft)
- Politique de logs (draft)

---

## 6. Audit GreenIT (M6) — Preuves
### Éléments de preuve utilisés
- Données M1 : bundle / TTI / parse JS
- Données M4 : RAM / latence / taux d’échec

### Éléments à ajouter plus tard
- Mesures EcoIndex sur écrans finaux
- Budgets frontend (bundle max par page)
- KPI sync (delta ratio, bytes/sync)

---

## 7. Référencement interne (suggestion)
Créer une convention stable :
- `docs/images/m1/...`
- `docs/images/m2/...`
- `docs/images/m3/...`
- `docs/images/m4/...`
- `docs/images/m5/...`
- `docs/images/m6/...`

Et lier les images depuis les pages wiki avec :
```md
![Titre de la capture](../docs/images/m4/throughput_comparison.png)
```

---

## 8. Preuves Web datées (captures, validations)

Dossiers sous `images/preuves/` du Wiki, un par sujet, nommés `<AAAA-MM-JJ>-<sujet>`. Le registre `.preuves/commits-documentes.txt` liste les commits du dépôt Web déjà documentés.

| Dossier | Contenu | Page |
| --- | --- | --- |
| `2026-11-02-refonte-rideau/` | Captures avant (`0d70257`) / après (`97ad1c3`) de la refonte Rideau : vue générale, parc matériel, incidents, détail d'incident, vue générale mobile | [Refonte Rideau](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Refonte-Rideau) |
| `2026-11-26-tests-utilisateurs/` | Captures V0 (`b8ae18f`) / V1 (`97ad1c3`) du parcours prioritaire ; `validate.txt` de la branche `docs/41-protocole-test-ux` | [Tests utilisateurs Web](https://github.com/StageOps-EIP/StageOps/wiki/Tests-utilisateurs-Web) |