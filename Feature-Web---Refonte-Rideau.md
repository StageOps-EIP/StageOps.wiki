# Refonte Rideau de l'application Web

La suite des choix d'interface et d'accessibilité est suivie dans [Décisions UX et accessibilité Web](https://github.com/StageOps-EIP/StageOps/wiki/Decisions-UX-et-accessibilite-Web).

## État

Travail proposé dans [la PR Web #7](https://github.com/StageOps-EIP/StageOps-web-app/pull/7), lié à [l'issue StageOps #36](https://github.com/StageOps-EIP/StageOps/issues/36). La PR attend une relecture puis une fusion ; cette page décrit le contenu de la branche, pas une fonctionnalité déjà intégrée à `main`.

## Direction

La nouvelle interface garde le logo Rideau et une palette pourpre, or et ivoire. Le fond, les panneaux, la navigation et les formulaires restent clairs. Les titres de travail utilisent DM Sans ; Fraunces reste dans le logotype.

Le tableau de bord présente la production issue des données de démonstration, sa checklist, les incidents actifs, les productions enregistrées et l'état du matériel. L'en-tête commun indique la section et le caractère local des données. Son raccourci de signalement ouvre directement le formulaire d'incident.

Les pages incidents, matériel, planning, équipe et paramètres utilisent les mêmes surfaces, contrôles et couleurs d'état. Les panneaux de l'éditeur 3D adoptent ces couleurs ; le canvas conserve le rendu du plateau. Les libellés d'état restent visibles avec leur couleur.

## Vérification

- `npm ci` et `npm run validate` avec Node 24 : architecture, 74 tests, lint, types et build validés.
- Inspection dans le navigateur du tableau de bord sur ordinateur et mobile, ainsi que des pages incidents, matériel, planning, plateau 3D, équipe et paramètres.
- Ouverture du formulaire d'incident depuis l'en-tête vérifiée.

## Limites connues

La production et le planning affichés proviennent encore des données de démonstration datées de février 2026. La refonte ne change ni la persistance, ni les modèles métier, ni le rendu Three.js. La validation finale dépend de la relecture et de la fusion de la PR.
