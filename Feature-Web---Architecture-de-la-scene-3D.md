# Feature — Web — Architecture de la scène 3D

16 octobre 2026. Statut : **fusionnée sur `main`** ([PR Web #3](https://github.com/StageOps-EIP/StageOps-web-app/pull/3), relue par Shundays06, merge `2d5e290`).

## Problème utilisateur

Le régisseur prépare l’implantation du plateau dans l’éditeur 3D puis la consulte dans **Plateau 3D**. Avant cette refonte :

- « Rétablir » ne revenait pas à la modification annulée ;
- un seul déplacement à la souris remplissait tout l’historique (une entrée par image) ;
- une scène enregistrée abîmée était remplacée sans prévenir par la scène vide ;
- le code de la scène mélangeait règles, stockage et React, sans test possible ; `components/stage3d` n’était plus utilisé.

## User story et issue liée

> En tant que développeur Web, je veux que la scène 3D (plateau et éditeur) suive le même découpage domaine / application / infrastructure que le workspace, afin de pouvoir tester ses règles, fiabiliser sa sauvegarde et préparer sa persistance distante.

- Issue : [StageOps #26](https://github.com/StageOps-EIP/StageOps/issues/26) — milestone 1, Réalignement et dette documentaire
- Dépendances : #22, #23, #24 ([Architecture Web](https://github.com/StageOps-EIP/StageOps/wiki/Architecture-Web))
- Décision : [ADR-002](https://github.com/StageOps-EIP/StageOps-web-app/blob/main/docs/adr/002-scene-3d-architecture.md)

## Périmètre livré / non livré

**Livré** : domaine de la scène (modèle, reducer, historique), store applicatif et port `SceneRepository`, adaptateur local validé avec migration, plateau et éditeur branchés sur un même store chargé à la demande, suppression du code mort, 20 tests.

**Non livré** : lien objets ↔ inventaire, scène par projet, synchronisation API.

## Parcours utilisateur

1. Ouvrir **Plateau 3D** → **Modifier la scène**.
2. Ajouter un praticable, le déplacer (gizmo ou panneau Propriétés).
3. Ctrl+Z annule tout le déplacement ; Ctrl+Y le rétablit.
4. Revenir sur **Vue Scène** : la scène modifiée est affichée, l’historique est conservé en revenant dans l’éditeur.
5. Recharger : la scène est conservée.

## Règles métier

- Une modification simple = une étape d’annulation ; un geste continu (gizmo, curseur, saisie, couleur) = une seule étape.
- Rétablir revient à l’état annulé ; une nouvelle modification vide la pile « rétablir » ; 50 étapes au maximum.
- Sélection, outil et préférences d’affichage ne sont pas annulables ni sauvegardés comme contenu.
- Une modification sans effet ne crée pas d’étape ; un élément supprimé n’est plus sélectionné.

## Architecture et données

| Couche | Fichiers | Rôle |
| --- | --- | --- |
| Domaine | `domain/scene-models.ts`, `domain/scene.ts`, `domain/scene-repository.ts` | modèle, reducer pur, historique, contrat de stockage |
| Application | `application/scene-store.ts` | commandes, snapshot stable, sauvegarde, alertes |
| Infrastructure | `infrastructure/scene/` | `localStorage`, validation, migration, identifiants |
| App | `app/scene-workspace.tsx`, `app/router.ts` | route lazy commune à `/stage` et `/editor` |
| Présentation | `contexts/SceneEditorProvider.tsx`, `hooks/useSceneEditor.ts`, `components/scene-editor/` | rendu et panneaux, via commandes |

Clé `stageops.scene.v1` ; l’ancienne clé `stageops-scene` est lue puis supprimée après la première sauvegarde réussie.

## API et dépendances

Aucune API (stockage navigateur) ; aucune nouvelle dépendance. Le port `SceneRepository` permettra un adaptateur PouchDB/CouchDB sans toucher l’éditeur.

## États d’erreur et limites connues

- Scène illisible : conservée telle quelle, scène par défaut affichée avec une alerte, aucune écriture pendant la session.
- Stockage indisponible ou quota atteint : alerte visible, changements gardés en mémoire.
- Une seule scène locale, non rattachée à un projet.

## Accessibilité, sécurité et hors-ligne

Alertes en `role="alert"` ; raccourcis désactivés pendant la saisie ; validation champ par champ des données lues ; fonctionne hors ligne.

## Tests et preuves

- 42 tests à la fusion (20 nouveaux : historique, gestes, sélection, repository, migration, corruption, quota, store) ; CI verte.
- Parcours navigateur : migration de l’ancienne clé, ajout et modification d’un objet, Ctrl+Z/Ctrl+Y, partage plateau/éditeur, rechargement, alerte et conservation d’une donnée corrompue, aucune erreur console.
- Bundle : entrée 292,95 Ko (inchangée), code de scène dans un chunk de 8,62 Ko.

## Procédure de démonstration

1. Vider le stockage du site, ouvrir **Plateau 3D**.
2. **Modifier la scène** → ajouter un praticable → X = 4.
3. Cliquer dans la scène, Ctrl+Z (X revient à 0), Ctrl+Y (X = 4).
4. **Vue Scène**, recharger : l’objet est toujours là.

## Historique des décisions

- 16/10/2026 — Reprise du contrat de l’ADR-001 pour la scène ; gestes explicites plutôt qu’un délai pour regrouper l’historique ; store créé dans une route lazy pour ne pas alourdir l’entrée (≈ 12 Ko évités).
- 16/10/2026 — Revue de Shundays06 (« Good structure, no crash report ») et fusion sur `main`.
