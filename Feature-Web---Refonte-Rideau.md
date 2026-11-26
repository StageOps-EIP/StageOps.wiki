# Refonte Rideau de l'application Web

La suite des choix d'interface et d'accessibilité est suivie dans [Décisions UX et accessibilité Web](https://github.com/StageOps-EIP/StageOps/wiki/Decisions-UX-et-accessibilite-Web).

## État

Travail d'Illan MASTEY, proposé dans [la PR Web #7](https://github.com/StageOps-EIP/StageOps-web-app/pull/7) et lié à [l'issue StageOps #36](https://github.com/StageOps-EIP/StageOps/issues/36) (fermée). La PR a été approuvée par HugoJanow et **fusionnée sur `main` le 02/11/2026** ([`97ad1c3`](https://github.com/StageOps-EIP/StageOps-web-app/commit/97ad1c3d0c19815fc3e9b14aa67cd6becb192518)). La CI est verte sur les trois derniers commits de la branche et sur `main` après la fusion (run [41452833250](https://github.com/StageOps-EIP/StageOps-web-app/actions/runs/41452833250)).

Cette version est la **V1** des tests utilisateurs : voir [Tests utilisateurs Web](https://github.com/StageOps-EIP/StageOps/wiki/Tests-utilisateurs-Web).

## Direction

La nouvelle interface garde le logo Rideau et une palette pourpre, or et ivoire. Le fond, les panneaux, la navigation et les formulaires restent clairs. Les titres de travail utilisent DM Sans ; Fraunces reste dans le logotype.

Le tableau de bord présente la production issue des données de démonstration, sa checklist, les incidents actifs, les productions enregistrées et l'état du matériel. L'en-tête commun indique la section et le caractère local des données. Son raccourci de signalement ouvre directement le formulaire d'incident.

Les pages incidents, matériel, planning, équipe et paramètres utilisent les mêmes surfaces, contrôles et couleurs d'état. Les panneaux de l'éditeur 3D adoptent ces couleurs ; le canvas conserve le rendu du plateau. Les libellés d'état restent visibles avec leur couleur.

## Vérification

- `npm ci` et `npm run validate` avec Node 24 : architecture, 74 tests, lint, types et build validés.
- Inspection dans le navigateur du tableau de bord sur ordinateur et mobile, ainsi que des pages incidents, matériel, planning, plateau 3D, équipe et paramètres.
- Ouverture du formulaire d'incident depuis l'en-tête vérifiée.

## Captures avant / après

Avant : `0d70257`, dernier commit de `main` avant la PR #7. Après : `97ad1c3`, `main` après la fusion. Captures Playwright du 26/11/2026, contexte navigateur neuf (scénario initial), 1440 × 900 et 390 × 844, avec le script `docs/ux/outils/capture-pages.mjs` du dépôt Web.

| Écran | Avant (`0d70257`) | Après (`97ad1c3`) |
| --- | --- | --- |
| Vue générale | ![Vue générale avant Rideau](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-02-refonte-rideau/avant-bureau-03-vue-generale.png) | ![Vue générale Rideau](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-02-refonte-rideau/apres-bureau-03-vue-generale.png) |
| Parc matériel | ![Parc matériel avant Rideau](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-02-refonte-rideau/avant-bureau-06-parc-materiel.png) | ![Parc matériel Rideau](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-02-refonte-rideau/apres-bureau-06-parc-materiel.png) |
| Incidents | ![Incidents avant Rideau](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-02-refonte-rideau/avant-bureau-08-incidents.png) | ![Incidents Rideau](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-02-refonte-rideau/apres-bureau-08-incidents.png) |
| Détail d'incident | ![Détail d'incident avant Rideau](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-02-refonte-rideau/avant-bureau-13-detail-incident-bmfl.png) | ![Détail d'incident Rideau](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-02-refonte-rideau/apres-bureau-13-detail-incident-bmfl.png) |
| Vue générale, téléphone | ![Mobile avant Rideau](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-02-refonte-rideau/avant-mobile-01-vue-generale.png) | ![Mobile Rideau](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-02-refonte-rideau/apres-mobile-01-vue-generale.png) |

Ce qui se voit : thème sombre à bascule remplacé par un thème clair unique ; en-tête commun avec « Données locales » et **+ Signaler un incident** ; Vue générale recentrée sur la production et « À traiter maintenant ». Le détail d'incident garde la même structure.

## Limites connues

La production et le planning affichés proviennent encore des données de démonstration datées de février 2026. La refonte ne change ni la persistance, ni les modèles métier, ni le rendu Three.js. Elle n'a pas encore été testée auprès de personnes extérieures ([#41](https://github.com/StageOps-EIP/StageOps/issues/41)).

## Traçabilité

Commits d'Illan MASTEY, intégrés par la PR #7 :

| Commit | Sujet |
| --- | --- |
| [`21cf060`](https://github.com/StageOps-EIP/StageOps-web-app/commit/21cf060118f2af42e7675b984a581bc30de3f59e) | feat(ui): adopt Rideau visual direction |
| [`c088d74`](https://github.com/StageOps-EIP/StageOps-web-app/commit/c088d749cc9ddc15b36bad01ee4175e3209694fa) | docs(ui): record Rideau design system and reference (`DESIGN.md`, maquette Figma) |
| [`9bffc91`](https://github.com/StageOps-EIP/StageOps-web-app/commit/9bffc91bf0882cc93dfa4ca96d7d3e5160717a5c) | docs(ui): link Rideau design guidance |
| [`70a66e3`](https://github.com/StageOps-EIP/StageOps-web-app/commit/70a66e39ca09075667fa8e0c3ad4d1da4e757936) | style(ui): remove legacy cyan styling from work screens |
| [`c025da6`](https://github.com/StageOps-EIP/StageOps-web-app/commit/c025da61c8513c64ef9c2eae725f01c6d6e5bf7f) | style(ui): keep Rideau light theme only (suppression du thème sombre et de sa bascule) |
| [`f825198`](https://github.com/StageOps-EIP/StageOps-web-app/commit/f825198afb9a29c772d8dd4e2fcb575d67634859) | feat(ui): refondre l'interface Rideau autour des usages de régie |
| [`97ad1c3`](https://github.com/StageOps-EIP/StageOps-web-app/commit/97ad1c3d0c19815fc3e9b14aa67cd6becb192518) | Fusion de la PR #7 sur `main` (HugoJanow) |

Diff de la PR : 46 fichiers modifiés hors captures (738 ajouts, 718 suppressions), dont la suppression de `lib/theme*.ts` et de `pages/settings/AppearanceSettings.tsx`, l'ajout de `WorkspaceTopbar.tsx` et de `DESIGN.md`.
