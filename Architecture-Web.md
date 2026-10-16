# Architecture Web StageOps

Révision du 16 octobre 2026. Périmètre : frontend Web uniquement.

## Pourquoi

Les transitions incidents/matériel étaient couplées à React et à localStorage. La navigation chargeait le moteur 3D même pour consulter les registres. Les règles de contribution n’étaient pas vérifiées automatiquement.

## Ce qui change

- Domaine pur : modèles, reducer atomique, contrat de repository.
- Application : commandes, snapshots stables, sauvegarde et notification des consommateurs.
- Infrastructure : validation des données locales, dates, clés historiques et gestion des erreurs.
- Composition app : sélection des adaptateurs et chargement lazy des pages.
- Présentation : provider React basé sur useSyncExternalStore ; aucune dépendance au stockage concret.
- CI et contrôle des imports/cycles ; Node 24 commun au poste, à Docker Web et à GitHub Actions.

## Scène 3D (16 octobre)

La scène 3D suit désormais le même découpage ([Architecture de la scène 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Architecture-de-la-scene-3D), PR #3 fusionnée) : `domain/scene*.ts` et `domain/timeline.ts` purs, `application/scene-store.ts`, `infrastructure/scene/`, route lazy `app/scene-workspace.tsx` qui partage un store entre `/stage` et `/editor`. La conduite ([Conduite 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Conduite-3D), PR #4) et le nouveau rendu ([Rendu 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Rendu-3D), PR #5) s’appuient dessus sans modifier les couches du workspace.

## Fonctionnement

Une commande utilisateur est appliquée au reducer. Incidents et matériel sont mis à jour ensemble, puis sauvegardés via le repository injecté. Un seul snapshot est publié à l’interface.

Les incidents clos/résolus ne sont plus actifs. Les équipements HS ou en réparation ne sont plus remis en service par la résolution d’un incident. Le stockage corrompu est conservé, et une alerte explique les limites de la session.

## Gain mesuré

L’entrée JS minifiée passe d’environ 1 434,86 Ko à 292,45 Ko (environ −80 %). La 3D est dans un chunk séparé d’environ 985,70 Ko. Ces chiffres mesurent le build, pas une latence utilisateur ; le poids de la 3D reste une dette.

## Vérifications

22 tests automatisés : CSV, reducer, repository, store, frontières et cycles. ESLint, types de l’application et des tests, build Vite.

Parcours navigateur vérifiés sur le build local :
1. création d’un incident lié à la Console Lumière GrandMA3 ;
2. matériel marqué À vérifier ;
3. rechargement avec conservation de l’état ;
4. prise en charge et résolution, retour Opérationnel ;
5. ouverture du Plateau 3D puis de l’éditeur ;
6. page inconnue avec retour à StageOps ;
7. aucune erreur console observée pendant ce parcours.

## Limites

Le workspace est stocké en `localStorage` ; l’adaptateur PouchDB prévu par l’ADR-0001 reste à écrire derrière le même contrat de repository ([Migration PouchDB / CouchDB](https://github.com/StageOps-EIP/StageOps/wiki/Migration-PouchDB-CouchDB)). Le conducteur et l’équipe lisent encore des fixtures historiques. L’auth, le thème et les préférences conservent leurs adaptateurs ; l’éditeur 3D a été migré (#26). La scène 3D reste locale, unique et non rattachée à un projet. La synchronisation multi-utilisateur, l’arbitrage inter-onglets, la provenance des causes À vérifier et les tests de parcours navigateur en CI ne sont pas livrés par ce lot.

## Contribuer

Lire ARCHITECTURE.md et AGENTS.md dans le dépôt Web. Une règle métier va dans le domaine ; une orchestration dans application ; un accès externe derrière un port et un adaptateur ; app choisit l’adaptateur. Utiliser npm run validate avant la PR. Une revue d’équipe et l’intégration restent nécessaires avant Done.

## Liens

- [Corrections de review du rendu 3D — Auto, PNG et portée des spots](https://github.com/StageOps-EIP/StageOps/wiki/Corrections-rendu-3D)
- [PR Web #2 — fusionnée avec autorisation d’Illan, merge e1208e2](https://github.com/StageOps-EIP/StageOps-web-app/pull/2)
- [CI GitHub réussie](https://github.com/StageOps-EIP/StageOps-web-app/actions/runs/38672492470)
- [Vue Architecture Web du Project](https://github.com/orgs/StageOps-EIP/projects/2/views/6)
- [Architecture détaillée et dette](https://github.com/StageOps-EIP/StageOps-web-app/blob/main/ARCHITECTURE.md)
- [ADR-001](https://github.com/StageOps-EIP/StageOps-web-app/blob/main/docs/adr/001-web-architecture.md)
- [#22 — Workspace](https://github.com/StageOps-EIP/StageOps/issues/22)
- [#23 — Routes](https://github.com/StageOps-EIP/StageOps/issues/23)
- [#24 — CI et documentation](https://github.com/StageOps-EIP/StageOps/issues/24)
- [#25 — Suite conducteur/équipe](https://github.com/StageOps-EIP/StageOps/issues/25)
- [#26 — Scène 3D](https://github.com/StageOps-EIP/StageOps/issues/26) · [PR Web #3](https://github.com/StageOps-EIP/StageOps-web-app/pull/3) · [ADR-002](https://github.com/StageOps-EIP/StageOps-web-app/blob/main/docs/adr/002-scene-3d-architecture.md)
- [#27 — Conduite 3D](https://github.com/StageOps-EIP/StageOps/issues/27) · [PR Web #4](https://github.com/StageOps-EIP/StageOps-web-app/pull/4)
- [#34 — Rendu 3D](https://github.com/StageOps-EIP/StageOps/issues/34) · [PR Web #5](https://github.com/StageOps-EIP/StageOps-web-app/pull/5) · [ADR-003](https://github.com/StageOps-EIP/StageOps-web-app/blob/refactor/34-rendu-3d/docs/adr/003-rendu-3d.md)

