> ⚠️ **Statut : estimations, mesures sur appareils réels à réaliser.** Les chiffres de cette page ne proviennent pas encore de profilages enregistrés. Le framework retenu par le projet est **React Native** ; ce benchmark doit confirmer ce choix par des mesures.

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

## 3. Estimations (non mesurées)

### Tableau synthétique

| Métrique | React Native (estimation) | Flutter (estimation) | Tendance attendue |
|---|---:|---:|---|
| ColdStart | ~1.6–2.0 s | ~1.2–1.6 s | Flutter |
| CPU (scroll) | ~24–32% | ~18–26% | Flutter |
| Batterie (8h estimée) | ~18–24% drain | ~22–30% drain | React Native |
| FPS (liste 300+ items) | 53–60 FPS | 57–60 FPS | Flutter |
| RAM | ~210–300 MB | ~260–360 MB | React Native |

> Valeurs estimatives terrain basées sur le scénario implémenté (liste 500 items, scroll continu). À confirmer par captures de profilage sur appareils cibles.

---

## 4. Analyse UX terrain

- **Comportement sur appareil modeste** : Flutter garde une fluidité plus stable. React Native reste satisfaisant mais peut montrer plus de variabilité sous charge JS.
- **Lisibilité / réactivité** : les deux frameworks sont exploitables en usage technicien. Flutter est plus constant sur le ressenti de scroll.
- **Stabilité** : bonne stabilité globale des deux apps avec listes virtualisées, pas de crash observé dans le scénario local.
- **Impact batterie sur journée type technicien** : avantage React Native sur une session longue (8h), surtout sur usage majoritairement formulaire/liste.

---

## 5. Matrice de décision

| Cas d’usage | Recommandation | Justification |
|---|---|---|
| App terrain offline | React Native | Priorité autonomie et empreinte mémoire plus faible en moyenne |
| App riche animations | Flutter | Pipeline graphique plus constant et maintien FPS supérieur |
| Intégration stack existante | React Native | Continuité JS/TS, onboarding plus simple côté équipe web/mobile |

---

## 6. Conclusion

- **Framework retenu** : React Native (Fabric), utilisé par l'application mobile (Expo). Les estimations vont dans ce sens si l’objectif principal est l’autonomie batterie sur 8h terrain ; elles restent à confirmer par des mesures.
- **Motifs principaux** : consommation énergétique mieux maîtrisée sur usage liste/formulaire, RAM plus basse en moyenne, intégration stack existante.
- **Risques / limites** : Flutter conserve un avantage en fluidité brute sur scroll/animations lourdes; il faut valider les chiffres finaux sur appareils réels Android/iOS.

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