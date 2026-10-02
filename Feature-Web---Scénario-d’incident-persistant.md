# Feature Web — Scénario d’incident persistant

## Problème utilisateur

Lorsqu’un régisseur signale un incident, l’information ne doit pas rester limitée à la page courante ni disparaître lors d’un rechargement. Pour une démonstration crédible, le registre des incidents, le matériel et le dashboard doivent utiliser le même état.

## User story et traçabilité

En tant que régisseur général, je veux déclarer un incident lié à un équipement afin que l’équipe voie immédiatement le problème et que l’information soit conservée.

- Issue produit : [StageOps #9](https://github.com/StageOps-EIP/StageOps/issues/9)
- Dépôt : [StageOps-web-app](https://github.com/StageOps-EIP/StageOps-web-app)
- Commit : [`4669f5c`](https://github.com/StageOps-EIP/StageOps-web-app/commit/4669f5c8d18279ea179fbc2c7c11133d5af7417a)
- Milestone : [2 — MVP intégré](https://github.com/StageOps-EIP/StageOps/milestone/5)

## Périmètre livré

- source de données partagée entre les pages Dashboard, Matériel et Incidents ;
- création d’un incident avec identifiant unique et date courante ;
- association à un équipement existant ;
- mise à jour du statut d’un incident ;
- conservation locale après navigation ou rechargement ;
- compteur et liste du dashboard recalculés depuis la même source ;
- bannière indiquant que le scénario a été modifié ;
- réinitialisation du jeu de données de démonstration ;
- confirmation visuelle après création, changement de statut ou réinitialisation.

## Hors périmètre actuel

- synchronisation distante et multi-utilisateur ;
- création, modification et suppression via l’API ;
- sélection explicite du domaine Lumière ou Son ;
- filtrage des incidents par date de production ;
- tests unitaires et tests d’intégration automatisés.

Ces éléments empêchent volontairement de considérer l’issue complète comme `Done`.

## Parcours utilisateur

1. Le régisseur ouvre le registre **Incidents**.
2. Il clique sur **Signaler un incident**.
3. Il renseigne le titre, la description, la priorité, l’équipement et son nom.
4. L’incident apparaît en tête de la colonne **Ouvert**.
5. Une confirmation explique que le dashboard a aussi été mis à jour.
6. Dans **Vue générale**, le compteur et la liste reflètent le nouvel incident.
7. Après rechargement, l’information reste présente.
8. **Réinitialiser la démo** restaure le scénario initial.

## Architecture et données

`DemoDataProvider` centralise les collections `equipment` et `incidents`. Le hook `useDemoData` expose les opérations d’ajout, de mise à jour et de réinitialisation. Les données modifiées sont sérialisées dans `localStorage` sous la clé `stageops.demo.workspace.v1` ; les dates sont reconstruites au chargement.

Cette couche est limitée au prototype. Elle doit pouvoir être remplacée par un adaptateur API sans changer le comportement attendu des écrans.

## Règles métier actuelles

- le titre, la description et l’auteur sont obligatoires ;
- un incident créé est initialement `open` ;
- la priorité est choisie parmi `low`, `medium`, `high` et `critical` ;
- l’équipement est optionnel ;
- un passage à `resolved` enregistre une date de résolution ;
- les incidents actifs sont les statuts `open` et `in-progress`.

## États d’erreur et limites connues

- une valeur locale illisible déclenche le retour au jeu de données initial ;
- aucune synchronisation serveur n’est encore tentée ;
- les modifications restent propres au navigateur utilisé ;
- le bundle Web comporte encore un avertissement de taille lié notamment au rendu 3D.

## Accessibilité et interface

- les modales utilisent un focus trap et se ferment au clavier ;
- les champs possèdent des libellés ;
- le parcours fonctionne en mode sombre ;
- la bannière de persistance est visible sur desktop dès qu’une modification existe ;
- les actions restent accessibles sur les tailles d’écran prises en charge.

## Tests et preuves

Validation manuelle effectuée le 2 octobre 2026 :

1. création d’un incident ;
2. apparition immédiate dans le Kanban ;
3. compteur passé de 8 à 9 incidents ;
4. rechargement de la page ;
5. incident toujours présent ;
6. apparition dans la liste priorisée du dashboard.

Vérifications techniques :

- `tsc -b` : succès ;
- build Vite : succès, 2 333 modules transformés ;
- ESLint : succès ;
- avertissement restant : chunk JavaScript principal d’environ 1,43 MB avant compression.

## Procédure de démonstration

Le script complet est disponible dans [`DEMO_FRONT.md`](https://github.com/StageOps-EIP/StageOps-web-app/blob/main/DEMO_FRONT.md). La démonstration dure environ 90 secondes et se termine par une réinitialisation pour pouvoir être répétée.

## Prochaines étapes

1. ajouter le domaine Lumière/Son et le contexte de date ;
2. connecter les opérations à l’API StageOps ;
3. gérer édition et suppression ;
4. ajouter les tests automatisés ;
5. mesurer le comportement hors ligne puis la resynchronisation.

## Historique des décisions

- **2026-10-02** — un état local partagé a été retenu pour rendre le prototype démontrable immédiatement, sans prétendre remplacer la synchronisation distante.
- **2026-10-02** — l’issue reste en cours tant que les critères API et qualité ne sont pas couverts.
