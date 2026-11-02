# Feature — Web — Rendu 3D : performances, réalisme et qualité adaptative

16 octobre 2026. Statut : **fusionnée sur `main`** le 2 novembre 2026 ([PR Web #5](https://github.com/StageOps-EIP/StageOps-web-app/pull/5), merge `0d70257`, CI verte ; corrections de revue de Shundays06 intégrées via la [PR #6](https://github.com/StageOps-EIP/StageOps-web-app/pull/6)). L’issue #34 reste ouverte : mesures sur PC réels à faire avant Done.

## Problème utilisateur

La conduite 3D fait tourner la scène en continu pendant la lecture ; elle doit être fluide sur **tout type de PC**, y compris un portable de bureau sans carte graphique, et assez réaliste pour préparer des lumières. Le rendu existant :

- calculait 60 images par seconde même immobile ;
- utilisait une douzaine de lumières dynamiques, dont 8 décoratives, et des ombres douces 2048 px sur chaque projecteur ;
- dessinait chaque pièce de mannequin avec son propre matériau ; recréait des textures sans les libérer (fuite mémoire GPU) ;
- se limitait à une boîte, sans faisceaux visibles, avec des intensités arbitraires.

## User story et issues liées

> En tant que régisseur, je veux un plateau 3D fluide sur n’importe quel ordinateur et assez réaliste pour préparer une conduite lumière, afin d’utiliser la prévisualisation en conditions réelles.

- Issue : [StageOps #34](https://github.com/StageOps-EIP/StageOps/issues/34) ; corrections de revue : [StageOps #35](https://github.com/StageOps-EIP/StageOps/issues/35) ([Corrections rendu 3D](https://github.com/StageOps-EIP/StageOps/wiki/Corrections-rendu-3D))
- Décision : [ADR-003](https://github.com/StageOps-EIP/StageOps-web-app/blob/refactor/34-rendu-3d/docs/adr/003-rendu-3d.md) (proposé, validation d’équipe)
- Dépend de : [Conduite 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Conduite-3D) (PR #4)

## Décision de stack

**Three.js + React Three Fiber conservés** (benchmark M1). Seule la couche de rendu de `components/scene-editor/` est réécrite ; domaine, store, historique et conduite ne changent pas. Options écartées : Babylon.js / PlayCanvas (migration complète, moins bons au M1), Three.js sans R3F (gain non démontré), WebGPU (support navigateur incomplet). Aucune nouvelle dépendance.

## Périmètre livré / non livré

**Livré**

| Domaine | Contenu |
| --- | --- |
| Performances | rendu à la demande ; budget de lumières temps réel ; budget d’ombres ; géométries fusionnées et partagées ; instanciation ; Lambert en Éco ; post-traitement et reflets chargés à la demande ; suppression des lumières décoratives et de la fuite de textures |
| Réalisme | plateau à l’italienne (nez de scène, cadre, 3 paires de pendrillons et frises, porteuses, salle en gradins) ; faisceaux visibles ; intensités physiques ; couleur des projecteurs enfin appliquée ; vues Ensemble / Salle / Régie / Dessus |
| Qualité | menu **Affichage** : Auto / Éco / Standard / HD, faisceaux, habillage, halo, vignette |
| Corrections de revue (#6) | Auto stable avec hystérésis, export PNG avec effets, portée des spots simulés |

**Non livré** : mesures sur PC réels, gobos, animation des lyres, éclairage réel des projecteurs hors budget.

## Parcours utilisateur

1. Ouvrir **Plateau 3D** : rendu Auto, aucune image calculée tant qu’on ne bouge pas.
2. Changer de point de vue : **Salle** (comme le public), **Régie**, **Dessus** (plan de feux, faisceaux atténués).
3. **Affichage** : choisir Éco sur un portable faible, HD sur un PC puissant ; masquer les faisceaux ou l’habillage si besoin.
4. Au-delà du budget, l’indicateur « 8/30 en temps réel » signale les projecteurs simulés ; le projecteur sélectionné est toujours calculé.

## Règles de rendu

| Niveau | Lumières réelles | Ombres | Résolution | Effets | Matériaux |
| --- | --- | --- | --- | --- | --- |
| Éco | 4 | 0 | 1× | aucun | Lambert |
| Standard | 8 | 2 (1024 px) | jusqu’à 1,5× | halo / vignette | PBR |
| HD | 16 | 4 (2048 px) | jusqu’à 2× | + MSAA ×4, reflets | PBR |

- Lumières réelles choisies par importance (sélection d’abord, puis intensité et ouverture) ; les autres spots sont simulés par leur **faisceau** et une **tache au sol** (une seule texture partagée), dans la limite de leur portée.
- **Auto** (corrigé en #6) : mesure seulement pendant une rotation, un déplacement ou une lecture ; deux fenêtres d’une seconde sous 30 i/s abaissent d’un niveau, quatre au-dessus de 55 i/s remontent ; résolution à 75 % seulement après lenteur persistante en Éco, réversible.
- Export PNG : une image rendue à la demande via la même chaîne que l’écran (halo/vignette compris).
- Les surfaces du plateau ne sont visibles que de l’intérieur (vue de dessus en coupe).

## Architecture et données

- `render-quality.ts` (niveaux, budgets, conversion des intensités 0–10 en unités physiques), `render-context.ts`, `auto-quality.ts` + `AutoQualityMonitor.tsx` (#6).
- `scene-geometries.ts` (mannequin, mobilier, fauteuils fusionnés et mis en cache), `ObjectShape.tsx`, `StageSet.tsx`, `LightBeam.tsx` (shader additif), `FloorPool.tsx` + `floor-pool-placement.ts` (#6).
- `EditorCanvas.tsx` : rendu à la demande, budgets, vues caméra, capture (`capture-scene.ts`, #6), chargement différé de `PostProcessingEffects` et `HdEnvironment`.
- Préférences : `rendering.quality`, `beams`, `stageDressing` ; l’ancien interrupteur « HD » est migré.

## Mesures

Scène lourde : 20 personnes, 50 chaises, 6 tables, 30 projecteurs. Build de production, Chromium en rendu **logiciel** SwiftShader (bien plus lent qu’une vraie puce graphique : comparaisons uniquement).

| Mesure | Avant | Éco | Standard | HD |
| --- | --- | --- | --- | --- |
| Images calculées par seconde à l’arrêt | 2,3 (continu) | 0 | 0 | 0 |
| Appels de dessin par image | 2 744 | 201 | 223 | 228 |
| Textures GPU créées | 111 | 6 | 27 | 34 |
| Images/s en rotation de caméra | 2,3 | 2,9 | 1,9 | 0,8 |

Effet du nombre de lumières réellement calculées (Éco, sans faisceaux) : 30 → 1 image/s ; 6 → 3,3 ; 0 → 11,5. C’est la mesure qui a imposé le budget de lumières.

Bundle : chunk 3D 990,54 → 939,44 Ko (gzip 263,3 → 253,4) ; post-traitement 68 Ko et reflets HD 54 Ko chargés à la demande ; entrée de l’app inchangée (292,96 Ko).

**À compléter** : mêmes mesures sur un portable de bureau sans carte graphique et sur un PC fixe (images/s en lecture de conduite, niveau choisi par Auto).

## États d’erreur et limites connues

- Un projecteur simulé n’éclaire pas réellement les objets et ne projette pas d’ombre (signalé par l’indicateur).
- Intensités désormais physiques : l’aspect des scènes existantes change.
- Les seuils d’Auto (30 / 55 i/s) sont des valeurs de départ à confirmer sur PC réels.
- Les étiquettes HTML (noms des comédiens) ne figurent pas dans l’export PNG.

## Accessibilité, sécurité et hors-ligne

Boutons de vue et menu Affichage accessibles au clavier ; qualité Éco pour les machines modestes (GreenIT : aucune image calculée à l’arrêt) ; aucune ressource externe téléchargée ; fonctionne hors ligne.

## Tests et preuves

- 74 tests (65 de la PR #5 + 9 de la PR #6 : Auto à 60 i/s soutenus, inactivité/reprise, baisse/récupération, courte baisse, PNG avec/sans compositeur, portée verticale/oblique) ; architecture, lint, types, build ; CI verte.
- Navigateur : vues Ensemble/Salle/Régie/Dessus en Éco/Standard/HD, parcours complet de la conduite sur le nouveau moteur, corrections #6 vérifiées en local, aucune erreur console.

## Procédure de démonstration

1. Ouvrir **Plateau 3D** avec une scène de 4 comédiens et 5 projecteurs.
2. Vue **Salle** : faisceaux, taches au sol, ombres des comédiens.
3. **Affichage → Éco** : rendu sans ombres ni effets, toujours lisible ; indicateur « 4/5 en temps réel ».
4. Vue **Dessus** : plan de feux lisible, faisceaux atténués.
5. Lire la conduite en Auto : le niveau affiché s’adapte à la machine.

## Historique des décisions

- 16/10/2026 — Refonte demandée avant de poursuivre la conduite (« tout type de PC », performances et rendu).
- 16/10/2026 — Mesures initiales : le coût dominant est le nombre de lumières par pixel → budget de lumières + simulation des autres.
- 02/11/2026 — PR #5 recentrée sur `main` après la fusion de la #4, puis fusionnée.
- 16/10/2026 — Revue de Shundays06 : trois régressions corrigées (#35, PR #6), relues, vérifiées et fusionnées par Hugo dans la branche de rendu.
