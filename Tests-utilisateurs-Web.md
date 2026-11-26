# Tests utilisateurs Web

Préparation des tests auprès de personnes extérieures, demandés par [l'issue StageOps #41](https://github.com/StageOps-EIP/StageOps/issues/41). Aucun test n'a encore eu lieu : cette page décrit le protocole et les versions de référence. Les résultats seront ajoutés ici, anonymisés, après chaque round.

La prospection des testeurs est suivie dans [Recherche utilisateurs et prospection métier](https://github.com/StageOps-EIP/StageOps/wiki/Recherche-utilisateurs-et-prospection).

## État

- Documents dans le dépôt Web, dossier [`docs/ux/`](https://github.com/StageOps-EIP/StageOps-web-app/tree/72fc772ba41556e5f9ad276acfd7cf5aeff3d9f4/docs/ux), proposés par [la PR Web #10](https://github.com/StageOps-EIP/StageOps-web-app/pull/10) (HugoJanow). La PR est **en relecture, non fusionnée**.
- CI verte sur les trois pushes de la branche `docs/41-protocole-test-ux`, puis sur sa tête `72fc772` après nettoyage de l’historique ([run](https://github.com/StageOps-EIP/StageOps-web-app/actions/runs/45789688058)).
- Tests réalisés : 0. L'issue #41 reste ouverte.

## Contenu

| Document | Rôle |
| --- | --- |
| `scenarios.md` | Trois situations : régisseur qui prépare l'implantation la veille sur PC, technicien qui signale une panne en plein montage sur mobile, directeur technique qui fait le point avant l'ouverture. Chacune décrit les écrans réellement utilisés, ce qui aide et ce qui freine. |
| `parcours-prioritaire.md` | Plateau 3D → équipement hors service → incident → assignation, étape par étape : écran, frictions probables, moment décisif. |
| `protocole-round1.md` | Consigne lue mot pour mot, observations, critères de réussite, mesures, déroulé d'une session de 30 minutes en visio avec un observateur qui n'aide pas et un preneur de notes. |
| `fiche-test-template.md` | Fiche à remplir pour chaque personne testée, identifiée par un code (`T1`, `T2`…), sans donnée personnelle. |
| `versions.md` | Suivi V0 → V1 → V2 → V3 : problème observé, modification, raison, résultat au test suivant. |
| `v0/`, `v1/` | 19 captures datées par version (13 bureau, 6 mobile), mêmes noms de fichiers pour comparer page par page. |

## Constat qui oriente le round 1

Deux étapes du parcours prioritaire sont impossibles dans la version actuelle :

- **repérer l'équipement hors service dans la 3D** : la scène n'est pas reliée à l'inventaire ([#33](https://github.com/StageOps-EIP/StageOps/issues/33)) ; le plateau par défaut affiche « 0 objets » ;
- **assigner l'incident** : le modèle `Incident` n'a pas de responsable ; « Prendre en charge » change le statut sans enregistrer de nom.

Le protocole garde ces étapes : on mesure ce que la personne attend de l'outil et ce qu'elle fait quand il ne répond pas. La réussite de l'étape 4 est donc « constater l'absence ou trouver un contournement, sans action destructrice ».

## Versions de référence

| Version | Commit | Description |
| --- | --- | --- |
| V0 | [`b8ae18f`](https://github.com/StageOps-EIP/StageOps-web-app/commit/b8ae18f) (24/09/2026) | Prototype d'origine, avant la refonte du 25 septembre |
| V1 | [`97ad1c3`](https://github.com/StageOps-EIP/StageOps-web-app/commit/97ad1c3d0c19815fc3e9b14aa67cd6becb192518) (02/11/2026) | Direction artistique Rideau, voir [Refonte Rideau](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Refonte-Rideau). Version testée au round 1 |
| V2, V3 | — | Définies après les rounds 1 et 2 |

La V0 exige une connexion vérifiée par l'API Go. Pour la capturer sans backend, le script de capture place un jeton factice et répond lui-même à `/api/auth/me` avec un compte fictif `regie@exemple.fr`. Le code de la V0 n'est pas modifié. Les liens directs vers une fiche n'existant pas en V0, la fiche matériel et le détail d'incident sont ouverts par un clic.

| Écran | V0 (`b8ae18f`) | V1 (`97ad1c3`) |
| --- | --- | --- |
| Vue générale | ![V0 tableau de bord](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-26-tests-utilisateurs/v0-bureau-03-vue-generale.png) | ![V1 vue générale](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-26-tests-utilisateurs/v1-bureau-03-vue-generale.png) |
| Plateau 3D (étape 1-2) | ![V0 vue scène](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-26-tests-utilisateurs/v0-bureau-04-plateau-3d.png) | ![V1 plateau 3D](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-26-tests-utilisateurs/v1-bureau-04-plateau-3d.png) |
| Détail de l'incident BMFL (étape 4) | ![V0 détail incident](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-26-tests-utilisateurs/v0-bureau-13-detail-incident-bmfl.png) | ![V1 détail incident](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-26-tests-utilisateurs/v1-bureau-13-detail-incident-bmfl.png) |
| Incidents, téléphone | ![V0 incidents mobile](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-26-tests-utilisateurs/v0-mobile-04-incidents.png) | ![V1 incidents mobile](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-26-tests-utilisateurs/v1-mobile-04-incidents.png) |

Ce que montrent les captures de la V0 : pas de mise en page mobile (le menu occupe l'écran à 390 px) ; indicateur « Synchronisé il y a 5s » fixe ; bouton **Escalader** qui ferme seulement la fenêtre ; données fictives propres à chaque page.

## Protocole en bref

- 30 minutes en visio avec partage d'écran ; au moins trois personnes du spectacle.
- Tâche principale (8 minutes au plus) : « En partant du plateau en 3D, retrouvez quel projecteur est hors service, ouvrez l'incident qui le concerne, et faites en sorte qu'une personne de l'équipe soit chargée de le traiter. »
- Mesures : réussite par étape, temps, hésitations (pause de plus de 5 s, va-et-vient sans clic), erreurs (graves si elles changent une donnée), aides, verbatims, facilité perçue de 1 à 7.
- Données remises à zéro avant chaque session ; consentement signé ; enregistrements hors du dépôt et du Wiki.

## Preuves

- Validation de la branche (commit `7f399f5`, devenu `72fc772` après nettoyage de l’historique, code identique ; Node 24) : architecture, **74 tests** réussis, lint, types et build ; chunk d'entrée 292,99 Ko (94,28 Ko gzip). Sortie complète : [validate.txt](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-26-tests-utilisateurs/validate.txt). Aucun code applicatif n'est modifié.
- CI GitHub Actions verte sur les trois pushes de la branche (runs 45781861179, 45782386711, 45785325286).
- Captures : dossier `images/preuves/2026-11-26-tests-utilisateurs/` du Wiki et `docs/ux/v0`, `docs/ux/v1` du dépôt Web.

## Traçabilité

| Commit | Sujet |
| --- | --- |
| [`fe0b436`](https://github.com/StageOps-EIP/StageOps-web-app/commit/fe0b436976e5deca4753de09b00fe989c2304931) | docs(ux): préparer le round 1 de tests utilisateurs et figer la V0 |
| [`c3e20a4`](https://github.com/StageOps-EIP/StageOps-web-app/commit/c3e20a4d217540513cf541d81eef4c1887b2c72b) | docs(ux): ajouter les captures datées de la V1 (DA Rideau) |
| [`72fc772`](https://github.com/StageOps-EIP/StageOps-web-app/commit/72fc772ba41556e5f9ad276acfd7cf5aeff3d9f4) | docs(ux): faire de la V0 le prototype de septembre (b8ae18f) |

Le premier commit prenait `0d70257` comme V0 ; c'était déjà une version refondue. Le troisième corrige ce choix.

## Suite

1. Fixer le mode d'accès des testeurs (URL de prévisualisation ou contrôle à distance).
2. Mener les sessions du round 1 et remplir une fiche par personne.
3. Créer une issue par difficulté observée chez au moins deux personnes ; remplir la ligne V1 de `versions.md`.
4. Mettre à jour les chiffres de [Recherche utilisateurs et prospection métier](https://github.com/StageOps-EIP/StageOps/wiki/Recherche-utilisateurs-et-prospection) uniquement à partir de tests réels.
