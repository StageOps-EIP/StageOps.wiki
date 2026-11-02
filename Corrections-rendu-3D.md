# Corrections de review du rendu 3D

16 octobre 2026. Statut : **validé et fusionné par Hugo** dans `refactor/34-rendu-3d` (PR #6, merge `84dad4b`) ; livré sur `main` avec la PR #5 fusionnée le 2 novembre 2026 (issue #35 fermée).

## Origine et portée
Trois régressions relevées sur la PR Web #5 : dégradation Auto malgré 60 FPS stables, capture PNG contournant les effets, spots simulés au-delà de leur portée. Correctifs Web uniquement, sans dépendance supplémentaire ni modification Backend/Mobile.

## Corrections
- Auto utilise des fenêtres de mesure uniquement pendant une lecture, une rotation caméra ou un déplacement. Deux fenêtres sous 30 FPS abaissent la qualité ; quatre au-dessus de 55 FPS la remontent. L’inactivité est exclue, HD ne déclenche pas de fallback automatique et la résolution réduite peut revenir à la normale.
- PNG utilise le compositeur actif puis lit immédiatement le canvas, avec repli sur le rendu direct si les effets sont absents.
- Les spots simulés comparent le trajet oblique vers le sol à leur portée. La convention existante distance zéro → 30 m est conservée.

## Validation
La suite compte 74 tests, dont 9 nouveaux cas ciblés : 60 FPS soutenus, inactivité/reprise, interruption sans image intermédiaire, baisse/récupération, courte baisse, PNG avec/sans compositeur, portée verticale/oblique. La CI de la PR contrôle architecture, lint, types et build.
Dans le navigateur : éditeur, sélection Standard et clic Export PNG avec bloom/vignette, aucune erreur console observée. La comparaison visuelle des fichiers PNG et les mesures sur PC physiques restent à valider par Hugo.

## Revue et démonstration
1. Faire tourner la caméra ou lire la conduite en Auto ; arrêter/reprendre sans dégradation due au temps d’inactivité.
2. En Standard, exporter avec vignette puis sans effets et comparer.
3. En Éco, dépasser 4 spots actifs ; pour un spot simulé placé à 8 m, passer de 2 m à 10 m de portée.
Hugo valide et fusionne la correction dans sa branche avant de fusionner la PR #5. Aucun correctif n’est déclaré Done avant sa validation.

**Validation d’Hugo (16/10)** : `npm run validate` en local sur `dd145b4` (74 tests, architecture, lint, types, build) ; rendu du plateau en Auto et parcours complet de la conduite (lecture, correction en pause, Annuler/Rétablir, rechargement) sans erreur console ni régression. PR approuvée puis fusionnée. Les mesures sur PC physiques restent à faire (voir [Rendu 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Rendu-3D)).

## Traçabilité
- [Issue #35](https://github.com/StageOps-EIP/StageOps/issues/35)
- [PR de correction #6](https://github.com/StageOps-EIP/StageOps-web-app/pull/6), commit e9b9afb
- [PR d’Hugo #5](https://github.com/StageOps-EIP/StageOps-web-app/pull/5)
- [Guide et scénarios détaillés](https://github.com/StageOps-EIP/StageOps-web-app/blob/review-35-render-fixes/docs/REVIEW_RENDER_3D.md)
