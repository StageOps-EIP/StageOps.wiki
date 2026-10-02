# Feature Web — Gestion cohérente des incidents

## Problème utilisateur

Lorsqu’un régisseur signale un incident, l’information ne doit pas rester limitée à la page courante ni disparaître lors d’un rechargement. Le registre des incidents, le parc matériel et le dashboard doivent exploiter la même donnée opérationnelle.

## User story et traçabilité

En tant que régisseur général, je veux déclarer un incident lié à un équipement afin que l’équipe voie immédiatement le problème et que l’état du matériel soit cohérent dans toute l’application.

- Issue produit : [StageOps #9](https://github.com/StageOps-EIP/StageOps/issues/9)
- Dépôt : [StageOps-web-app](https://github.com/StageOps-EIP/StageOps-web-app)
- Milestone : [2 — MVP intégré](https://github.com/StageOps-EIP/StageOps/milestone/5)

## Périmètre livré

- source de données partagée entre Dashboard, Matériel et Incidents ;
- création d’un incident avec identifiant unique et horodatage ;
- association facultative à un équipement ;
- conservation locale après navigation ou rechargement ;
- passage automatique de l’équipement à `À vérifier` lorsqu’un incident actif lui est associé ;
- remise à l’état `Opérationnel` à la résolution, seulement s’il ne reste aucun autre incident actif ;
- compteur et liste du dashboard recalculés depuis la même source ;
- confirmations visuelles après création ou changement de statut.

Il n’existe pas de « mode démo » dans l’application : le parcours utilise les fonctionnalités réelles du workspace local.

## Hors périmètre actuel

- synchronisation distante et multi-utilisateur ;
- création, modification et suppression via l’API ;
- sélection explicite du domaine Lumière ou Son ;
- filtrage des incidents par date de production ;
- tests unitaires et tests d’intégration automatisés.

Ces éléments empêchent de considérer l’issue complète comme `Done`.

## Parcours utilisateur

1. Le régisseur ouvre le registre **Incidents**.
2. Il clique sur **Signaler un incident**.
3. Il renseigne le titre, la description, la priorité, l’équipement et son nom.
4. L’incident apparaît dans la colonne **Ouvert**.
5. L’équipement lié passe à **À vérifier**.
6. Dans **Vue générale**, les indicateurs et la liste sont actualisés.
7. Après rechargement, l’information reste présente.
8. Lorsque l’incident est résolu, le matériel redevient opérationnel s’il n’a aucun autre incident actif.

## Architecture et données

`OperationalDataProvider` centralise les collections `equipment` et `incidents`. Le hook `useOperationalData` expose les opérations d’ajout et de mise à jour. Les données sont sérialisées dans `localStorage` sous la clé `stageops.workspace.v1` et les dates sont reconstruites au chargement.

Cette couche forme le workspace hors-ligne du frontend. Elle sera remplacée ou complétée par un adaptateur API et la synchronisation CouchDB sans modifier le contrat attendu par les écrans.

## Règles métier

- le titre, la description et l’auteur sont obligatoires ;
- un incident créé est initialement `open` ;
- la priorité appartient à `low`, `medium`, `high` ou `critical` ;
- l’équipement est optionnel ;
- tout incident actif lié à un équipement impose au minimum l’état `to-check` ;
- un passage à `resolved` enregistre une date de résolution ;
- un équipement n’est remis à `ok` que si aucun autre incident actif ne lui est associé ;
- les incidents actifs sont les statuts `open` et `in-progress`.

## États d’erreur et limites connues

- une valeur locale illisible déclenche le retour au jeu de données initial ;
- aucune synchronisation serveur n’est encore tentée ;
- les modifications restent propres au navigateur utilisé ;
- le bundle Web comporte encore un avertissement de taille lié notamment au rendu 3D.

## Validation

Vérifications techniques effectuées le 2 octobre 2026 :

- `tsc -b` : succès ;
- build Vite : succès, 2 333 modules transformés ;
- ESLint : succès ;
- aucun libellé ou contrôle de « mode démo » dans le parcours ;
- avertissement restant : chunk JavaScript principal d’environ 1,43 Mo avant compression.

La procédure fonctionnelle est disponible dans [`PARCOURS_INCIDENT.md`](https://github.com/StageOps-EIP/StageOps-web-app/blob/main/PARCOURS_INCIDENT.md).

## Prochaines étapes

1. ajouter le domaine Lumière/Son et le contexte de date ;
2. connecter les opérations à l’API StageOps ;
3. gérer édition et suppression ;
4. ajouter les tests automatisés ;
5. mesurer le comportement hors ligne puis la resynchronisation.

## Historique des décisions

- **2026-10-02** — un workspace local partagé a été retenu comme première brique offline-first.
- **2026-10-02** — les éléments de « mode démo » ont été supprimés : la présentation repose uniquement sur le fonctionnement réel de l’application.
- **2026-10-02** — l’issue reste en cours tant que les critères API et qualité ne sont pas couverts.
