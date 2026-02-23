> ⚠️ **Page template** — à compléter dès réception du benchmark M2.

## 1. Objectif
Comparer les frameworks mobile pour l’usage terrain (techniciens / régie) :

- **React Native (Fabric)**
- **Flutter (Skia / Impeller)**

Axes :
- démarrage à froid (Cold Start)
- CPU / batterie
- fluidité 2D (maintien 60 FPS)
- UX en situation de terrain (usage 8h)

---

## 2. Méthodologie attendue
### Environnements de test
- Android : [modèle / version]
- iOS : [modèle / version]
- Conditions réseau : [Wi-Fi / 4G / offline]
- Build : release (pas debug)

### Scénarios de test
- ouverture application (cold start)
- scroll sur liste de matériel (300+ items)
- navigation entre écrans
- sync offline/online (si testé)
- session longue (ex: 30 min à 1h)

### Métriques
- ColdStart (ms)
- CPU moyen / pic (%)
- batterie consommée (%/h)
- FPS moyen / frame drops
- RAM moyenne / pic

---

## 3. Résultats (à compléter)
### Tableau synthétique
| Métrique | React Native | Flutter | Gagnant |
|---|---:|---:|---|
| ColdStart | TBD | TBD | TBD |
| CPU (scroll) | TBD | TBD | TBD |
| Batterie (8h estimée) | TBD | TBD | TBD |
| FPS (liste 300+ items) | TBD | TBD | TBD |
| RAM | TBD | TBD | TBD |

---

## 4. Analyse UX terrain (à compléter)
- comportement sur appareil modeste
- lisibilité / réactivité
- stabilité
- impact batterie sur journée type technicien

---

## 5. Matrice de décision (à compléter)
| Cas d’usage | Recommandation | Justification |
|---|---|---|
| App terrain offline | TBD | TBD |
| App riche animations | TBD | TBD |
| Intégration stack existante | TBD | TBD |

---

## 6. Conclusion M2 (à compléter)
- Framework recommandé :
- Motifs principaux :
- Risques / limites :

---

## 7. Preuves
Ajouter ici :
- captures de profiling (CPU/RAM)
- résultats batterie
- graphes FPS / jank
- tableaux de benchmark

> Exemple de chemins :
> - `docs/images/m2/coldstart.png`
> - `docs/images/m2/cpu-battery.png`
> - `docs/images/m2/fps-scroll.png`