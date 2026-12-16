# Feature — Web — Conduite 3D (prévisualisation)

16 octobre 2026. Statut : **fusionnée sur `main`** le 2 novembre 2026 ([PR Web #4](https://github.com/StageOps-EIP/StageOps-web-app/pull/4), approuvée par Shundays06, CI verte). Issues #28 à #31 fermées ; l’epic #27 reste ouverte pour #32 et #33.

## Problème utilisateur

La conduite d’un spectacle est encore sur papier : « 02:30 — Q12 — Kevin entre côté jardin, découpe 3 à 35° ». Le régisseur ne peut pas visualiser l’enchaînement des entrées et des lumières avant les répétitions, ni corriger un placement en le voyant.

## User story et issues liées

> En tant que régisseur, je veux saisir ma conduite (minute de la pièce, numéro de cue, entrées des comédiens, états lumière) et la rejouer sur le plateau 3D, afin de vérifier les placements et les lumières et de corriger directement ce qui ne va pas.

- Epic : [StageOps #27](https://github.com/StageOps-EIP/StageOps/issues/27)
- Sous-issues livrées : [#28 mannequins et mobilier](https://github.com/StageOps-EIP/StageOps/issues/28), [#29 modèle de la conduite](https://github.com/StageOps-EIP/StageOps/issues/29), [#30 lecture](https://github.com/StageOps-EIP/StageOps/issues/30), [#31 modification en pause](https://github.com/StageOps-EIP/StageOps/issues/31)
- À faire : [#32 export/impression](https://github.com/StageOps-EIP/StageOps/issues/32), [#33 lien inventaire et incidents](https://github.com/StageOps-EIP/StageOps/issues/33)
- Dépend de : [Architecture de la scène 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Architecture-de-la-scene-3D) (#26)

## Choix retenus avec l’utilisateur

- Des **moments clés** (« frames »), pas une vidéo : l’application calcule les états intermédiaires.
- Repère **minute de la pièce et numéro de cue**.
- Transition **coupe** ou **progressive**, au choix pour chaque élément et chaque cue.
- **Mannequins simples** nommés et mobilier sans texture (chaise, table) pour commencer.
- En **pause**, toute correction est enregistrée à l’instant affiché.

## Périmètre livré / non livré

**Livré** : mannequins (debout, assis, allongé) et mobilier ; cues ; transitions ; mode Décor / Conduite ; lecture, pause, cue précédent/suivant, curseur mm:ss ; liste de conduite modifiable ; ligne de temps ; modification en pause avec création et numérotation automatiques des cues ; transition modifiable dans Propriétés.

**Non livré** : export/impression de la conduite, lien avec l’inventaire, animation de marche, interpolation de rotation par le plus court chemin.

## Parcours utilisateur

1. **Décor** : placer les comédiens, le mobilier et les projecteurs (état avant le premier cue).
2. **Conduite** : placer le curseur à une minute, déplacer une personne ou régler un projecteur → un cue est créé (ex. Q1 à 00:05).
3. Nommer le cue dans la liste (« Kevin entre côté jardin »), choisir sa transition dans Propriétés.
4. **Lecture** (Espace) ; à tout moment **pause**, corriger : la correction est enregistrée à cet instant (ex. Q1.5 créé entre Q1 et Q2).
5. ⏮ ⏭ pour passer d’un cue à l’autre, comme « GO » en régie.

## Règles métier

- Un cue fixe l’état **atteint** à sa minute ; avant le premier cue, c’est l’état Décor.
- **Coupe** : l’élément garde son état puis change à la minute du cue.
- **Progressive** : le changement se fait pendant N secondes avant le cue, ou depuis le cue précédent de l’élément si la durée est vide (« auto »).
- Une entrée en scène est visible dès le début de son mouvement ; posture et disparition au moment du cue.
- Valeurs enregistrées dans les cues : position, orientation, posture, visibilité (personnes, objets) ; position, cible, intensité, température, couleur, angle, visibilité (projecteurs). Nom, matériau, dimensions modifient le Décor.
- Par défaut : personnes et objets en progressif « auto », projecteurs en coupe.
- Déplacer un cue déplace ses changements ; supprimer un cue ou un élément supprime les changements associés.
- Un glisser ou une saisie = une étape d’annulation ; une modification met la lecture en pause.

## Architecture et données

- Domaine : `scene-models.ts` (cues, transitions, valeurs animables), `timeline.ts` (calcul de l’état à un instant, numérotation, mm:ss), `scene.ts` (actions de conduite, mode Décor/Conduite).
- Application : `scene-store.ts`, avec un **canal de lecture séparé** : pendant la lecture, seuls le canvas, la ligne de temps et le panneau Propriétés se mettent à jour à chaque image.
- Infrastructure : validation de la conduite (cues et éléments référencés existants, clés connues uniquement).
- Présentation : `ConduitePanel`, section Conduite de Propriétés, `useDisplayedScene`.
- Sauvegarde : `timeline` dans `stageops.scene.v1` ; une sauvegarde sans `timeline` = conduite vide.

## API et dépendances

Aucune API, aucune nouvelle dépendance. Les mannequins et le mobilier sont des formes géométriques (aucun fichier 3D à télécharger).

## États d’erreur et limites connues

- Une conduite illisible rend toute la scène illisible : elle est conservée et signalée, jamais écrasée.
- Rotation interpolée composante par composante (un demi-tour peut passer « du mauvais côté »).
- Pas encore d’alerte si un projecteur utilisé est en panne (#33).

## Accessibilité, sécurité et hors-ligne

Espace pour lecture/pause, boutons nommés (« Cue précédent », « Lecture »…), curseur avec valeur mm:ss lue par les lecteurs d’écran ; validation stricte des données ; fonctionne hors ligne.

## Tests et preuves

- 62 tests sur la branche (interpolation, coupe/progressif, chevauchements, cues non triés, numérotation, création en pause, annulation, suppressions, persistance et références).
- Parcours navigateur : Kevin caché au Décor (x = −8) → Q1 00:05 il entre → Q2 00:15 au centre, assis, Spot jardin monté → lecture → à 00:10 x = −4 (calculé) → en pause, Kevin avancé → **Q1.5** créé à 00:10 → à 00:12,5 le trajet passe par la correction → Annuler retire Q1.5, Rétablir le remet → rechargement conservé → aucune erreur console.

## Procédure de démonstration

1. Vider le stockage du site, **Plateau 3D** → **Modifier la scène**.
2. Ajouter une Personne, la nommer « Kevin », X = −8, décocher Visible.
3. **Conduite** : curseur à 00:05, cocher Visible ; curseur à 00:15, X = 0, Assis ; régler l’intensité du Spot jardin.
4. ⏮ puis Espace : Kevin entre et marche, la lumière s’allume à Q2.
5. Pause à 00:10, déplacer Kevin vers l’avant-scène : Q1.5 apparaît ; relire.
6. Réinitialiser : vider le stockage du site.

## Lien avec l’inventaire (#33, PR Web #11, en revue)

Un projecteur ou un objet de la scène peut représenter un équipement de l’inventaire ; un cue qui l’utilise alors que l’équipement est à vérifier, hors service, en réparation ou supprimé affiche une alerte.

- **Lier** : sélectionner l’élément, champ « Équipement de l’inventaire » dans Propriétés. Une lumière se voit proposer le parc éclairage. Le statut, la fiche matériel et l’incident en cours sont accessibles depuis ce champ.
- **Alerte** : sous chaque cue concerné dans la Conduite (un clic sélectionne l’élément), total dans l’en-tête et rappel sur le plateau.
- **Règle** : un cue utilise un élément s’il est visible à sa minute, et allumé pour une lumière. Un cue qui l’éteint ne déclenche pas d’alerte ; un élément resté allumé est signalé à chaque cue suivant.
- **Données** : la scène ne garde que l’identifiant ; le statut est toujours lu dans l’inventaire courant. Un lien vers un équipement supprimé est signalé. Un objet dupliqué repart sans lien.
- **Limites** : le lien suit l’identifiant, pas le nom ; l’alerte ne bloque rien et n’est pas encore dans l’export de la conduite (#32).
- **Démonstration** : lier « Spot jardin » à « Projecteur LED Robe BMFL » (hors service), créer un cue où il s’allume : l’alerte apparaît sous le cue ; délier la fait disparaître.

Détail technique : section « Lien scène / inventaire » d’[ARCHITECTURE.md](https://github.com/StageOps-EIP/StageOps-web-app/blob/feat/33-conduite-inventaire/ARCHITECTURE.md).

## Impression et export de la conduite (#32, PR Web #12, en revue)

- **Accès** : lien « Imprimer / CSV » dans la barre de transport de la conduite (éditeur, mode Conduite), qui ouvre `/editor/conduite`.
- **Feuille imprimable** : n° de cue, minute, libellé, note et changements de chaque élément avec leur transition, en noir sur blanc, A4 paysage. Les boutons ne sont pas imprimés. Pour obtenir un PDF, choisir « Enregistrer en PDF » dans la boîte d’impression du navigateur (aucune bibliothèque PDF ajoutée).
- **CSV** : une ligne par changement (colonnes N° cue, Minute, Libellé, Note, Élément, Type, Changement, Transition), mêmes règles d’échappement et de protection contre les formules que l’export du matériel et des incidents (#21). Un cue sans changement garde sa ligne.
- **Limites** : les alertes matériel de #33 ne sont pas reprises ; la mise en page papier est vérifiée à l’écran en mode impression, pas sur imprimante.

## Historique des décisions

- 16/10/2026 — Recueil du besoin : conduite papier → moments clés, minute + numéro, coupe ou progressif, mannequins simples.
- 16/10/2026 — Un cue décrit l’**état atteint** (et non le début du mouvement) : c’est ce qui rend naturelle la correction « en pause » à n’importe quel instant.
- 02/11/2026 — PR #4 approuvée par Shundays06 le 21/10 puis fusionnée sur `main` (merge `02ccfd0`).
- 16/10/2026 — Le rendu 3D a été refondu avant de poursuivre (voir [Rendu 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Rendu-3D)).
- 11/12/2026 — #33 : la scène stocke seulement `equipmentId` et le statut est lu dans l’inventaire ; la scène ne dépend pas du workspace, le croisement se fait en présentation. PR Web #11 en revue, non fusionnée.
- 11/12/2026 — #32 : le PDF passe par l’impression du navigateur plutôt qu’une bibliothèque (pas de dépendance à arbitrer) ; le CSV réutilise la sérialisation partagée. PR Web #12 en revue, non fusionnée.

## Plan de plateau (#51)

À `/editor/plan` : vue de dessus cotée et imprimable de la scène, cue par cue, avec les distances à l’axe et au nez de scène, la hauteur des projecteurs, les déplacements entre deux cues et les équipements en panne. En revue, non fusionné.
