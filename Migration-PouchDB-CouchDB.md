# Migration PouchDB / CouchDB

Révision du 15 octobre 2026. Statut : **plan, non démarré**.

## Pourquoi cette page

StageOps a retenu PouchDB comme base locale des applications Web et Mobile et CouchDB comme base serveur ([ADR-0001](https://github.com/StageOps-EIP/StageOps-backend/blob/chore/vps-deployment/docs/adr/0001-go-fiber-pouchdb-couchdb.md), branche `chore/vps-deployment`, pas encore fusionnée sur `main`). Cette décision est maintenue.

Le code n'applique pas encore entièrement cette décision. Cette page décrit l'écart réel, vérifié dans les dépôts, et le chemin prévu pour le combler. Les autres pages du wiki y renvoient au lieu de présenter la réplication comme livrée.

## Décision maintenue

- **CouchDB** est la base serveur persistante.
- **PouchDB** est la base locale des applications Web et Mobile.
- **Go Fiber** porte les routes HTTP, les règles métier, les autorisations et l'audit.
- CouchDB reste privé tant qu'un accès de réplication authentifié et isolé par projet n'existe pas.

## État actuel

Vérifié dans le code le 15 octobre 2026.

| Brique | Cible | État actuel | Écart |
| --- | --- | --- | --- |
| Serveur | CouchDB | CouchDB 3.5 utilisé par l'API Go via son API HTTP (`internal/couch`), sur un réseau Docker privé | ✅ Conforme |
| Web | PouchDB | Workspace local en `localStorage` (`local-workspace.repository.ts`) derrière le contrat `workspace-repository.ts` | Adaptateur PouchDB à écrire ; les écrans ne dépendent pas du stockage concret |
| Mobile | PouchDB | SQLite (`expo-sqlite`), file d'événements locale et synchronisation maison vers `/sync/push` et `/sync/pull` | Ces routes n'existent sur aucune branche de l'API : la synchronisation mobile ne fonctionne pas encore |
| Réplication | PouchDB ↔ CouchDB | Aucune | À construire |

### Modèle de données

Le Web et le backend partagent les mêmes valeurs :

- statut matériel : `ok`, `to-check`, `hs`, `repair` ;
- gravité d'incident : `low`, `medium`, `high`, `critical` ;
- statut d'incident : `open`, `in-progress`, `resolved`, `closed`.

Le mobile utilise un modèle différent : `OK`, `A_VERIFIER`, `HS`, `EN_REPARATION` ; `FAIBLE`, `MOYENNE`, `ELEVEE` (pas de gravité critique) ; `OPEN`, `IN_PROGRESS`, `RESOLVED` (pas de statut clos).

La classification du matériel diffère aussi : catégories `sound`, `light`, `video`, `set`, `safety`, `rigging` côté Web ; modules `lighting`, `audio`, `stage` et types par module côté backend.

Répliquer des documents de formats différents produirait des données incohérentes. L'alignement du modèle est donc la première étape.

## Architecture cible proposée

Proposition à valider en équipe.

```mermaid
flowchart LR
  W[Web<br>PouchDB IndexedDB] -- réplication HTTPS --> P
  M[Mobile<br>PouchDB sur SQLite] -- réplication HTTPS --> P
  P[API Go Fiber<br>/api/sync/:projectId<br>JWT + droits projet] --> C1[(CouchDB<br>une base par projet)]
  W -- REST --> A[API Go Fiber<br>routes métier]
  M -- REST --> A
  A --> C2[(CouchDB<br>utilisateurs, audit,<br>permissions)]
```

- **Une base CouchDB par projet** : CouchDB ne gère pas de droits par document, l'isolation se fait donc par base.
- **Réplication via l'API Go** : l'API vérifie le JWT et l'accès au projet, puis ne relaie vers CouchDB que les routes du protocole de réplication (`_changes`, `_revs_diff`, `_bulk_docs`, `_bulk_get`, `_all_docs`, `_local/*`). CouchDB n'est jamais exposé directement.
- **Données sensibles hors réplication** : utilisateurs, secrets, audit, permissions et patch DMX restent sur les routes REST validées par Go, comme le prévoit l'ADR-0001.
- **Conflits** : CouchDB détecte les modifications concurrentes grâce aux révisions, choisit un gagnant déterministe et conserve les versions perdantes dans `_conflicts`. La résolution est **applicative** : une règle métier par type de document reste à définir. Ce n'est pas un mécanisme CRDT.
- **Synchronisation différentielle** : la réplication reprend depuis le dernier point de contrôle (`since`, document `_local`) et n'envoie que les révisions absentes de l'autre côté (`_revs_diff`).

## Étapes

| # | Étape | Dépôt | Critère de fin |
| --- | --- | --- | --- |
| 1 | Définir un schéma de document unique (type, projet, module, statuts, dates) | Wiki, puis les trois dépôts | Le même document est lu sans conversion par le Web, le mobile et l'API |
| 2 | Adaptateur PouchDB pour le workspace Web | `StageOps-web-app` | Les tests du repository passent avec PouchDB ; données conservées après rechargement |
| 3 | Route de réplication authentifiée et bases par projet | `StageOps-backend` | Un utilisateur sans accès au projet reçoit `403` ; CouchDB reste non exposé |
| 4 | Essai technique PouchDB sur SQLite dans l'application Expo | `StageOps-mobile-app` | Réplication aller-retour réussie sur un appareil réel ; compatibilité React Native 0.86 / Expo 57 confirmée |
| 5 | Remplacement de la file d'événements mobile par la réplication PouchDB | `StageOps-mobile-app` | Scénario hors ligne → reconnexion validé |
| 6 | Mesures de validation | Wiki | Page [04 - Sync & Offline-First (M3)](https://github.com/StageOps-EIP/StageOps/wiki/04-%E2%80%90-Benchmark-Sync-&-Base-Offline%E2%80%90First-(M3)) remplie avec des résultats mesurés |

Chaque étape doit devenir une issue du [GitHub Project](https://github.com/orgs/StageOps-EIP/projects/2), conformément à la méthodologie.

## Risques

- **PouchDB sur React Native** : l'adaptateur SQLite est natif et impose un *development build* Expo (Expo Go ne suffit plus). La compatibilité avec les versions utilisées doit être confirmée par l'essai de l'étape 4.
- **Écritures directes des clients** : un document répliqué ne passe pas par les services Go. Les règles de validation des documents synchronisables doivent être appliquées par l'API de réplication ou par une fonction `validate_doc_update` CouchDB.
- **Chiffrement local** : PouchDB ne chiffre pas les données locales. La menace F1 (appareil perdu) de l'[audit sécurité](https://github.com/StageOps-EIP/StageOps/wiki/06-%E2%80%90-Audit-S%C3%A9curit%C3%A9-(M6)) reste ouverte.
- **Données mobiles existantes** : les données de test présentes dans SQLite ne seront pas reprises automatiquement.

## Historique des décisions

- **2026-10-15** — la décision PouchDB/CouchDB est maintenue ; la documentation distingue désormais la cible de l'état réel du code.
