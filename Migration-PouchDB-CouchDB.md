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

----

## Résultat de l'essai sur le téléphone (issue #21, décembre 2026)

### Ce qu'on voulait savoir

PouchDB fonctionne-t-il dans l'application mobile (Expo SDK 58, React Native 0.88), sur un vrai
téléphone ? Et se synchronise-t-il avec CouchDB ?

### Comment on a testé

- **Code** : branche d'essai `chore/21-essai-pouchdb` du dépôt mobile, jamais mergée. Un écran
  de test caché, accessible depuis les Réglages.
- **Téléphone** : un iPhone, avec l'application lancée dans Expo Go.
- **Serveur** : un CouchDB 3.5.2 lancé dans Docker sur le PC (même version que le backend), avec
  une base de test « essai », sur le Wi-Fi local. Le serveur StageOps n'a pas été utilisé : sa
  passerelle de réplication n'existe pas encore.
- **Stockage dans le téléphone** : PouchDB 9, avec l'adaptateur `pouchdb-adapter-generic-sqlite`
  (0.1.2) et son pilote `pouchdb-sqlite-driver-expo` (0.1.0), qui s'appuie sur `expo-sqlite`.

### Résultats

| Test | Résultat |
|---|---|
| PouchDB démarre dans Expo Go | ✅ |
| Une fiche créée sur le téléphone arrive sur le serveur | ✅ |
| Une fiche créée sur le serveur arrive toute seule sur le téléphone, en quelques secondes | ✅ |
| Hors ligne, on continue d'écrire ; au retour du réseau, tout part tout seul | ✅ |
| Les données restent après la fermeture de l'application | ✅ |
| Même fiche modifiée des deux côtés : conflit détecté, même version gagnante partout | ✅ |
| Conflit résolu (garder une version ou l'autre) : les deux côtés retombent d'accord | ✅ |
| 1 000 fiches créées sur le téléphone | 272 ms |
| Envoi au serveur, puis re-téléchargement, de quelques milliers de fiches | environ 400 ms chacun |

Les temps sont indicatifs : Wi-Fi local, mesurés jusqu'au moment où la synchronisation se
déclare à jour.

### Points d'attention

- **L'adaptateur `expo-sqlite` est fragile** : très récent (0.1), prévu pour Expo SDK 57 (il a
  fallu forcer son installation avec la 58), maintenu par une seule personne, et son dépôt
  GitHub n'est plus accessible.
- **L'adaptateur le plus répandu**, `pouchdb-adapter-react-native-sqlite` (craftzdog), utilise
  des modules natifs absents d'Expo Go : il demande un development build, donc une licence
  Apple pour nos iPhones.
- **PouchDB a besoin de deux compléments** dans l'application : un générateur de nombres
  aléatoires (fourni par `expo-crypto`) et le module `events`.
- **En cas de conflit**, CouchDB choisit seul une version gagnante, sans regarder le contenu, et
  garde l'autre de côté. C'est à l'application de montrer les deux versions et de trancher (voir
  l'ADR-0002 du backend).

### Pas encore vérifié

- Android.
- Les photos jointes aux incidents : l'adaptateur de craftzdog signale des blocages possibles
  des pièces jointes sur React Native.
- La synchronisation avec le vrai serveur StageOps : passerelle de réplication, filtrage par
  théâtre et par projet, authentification.
- Le fonctionnement prévu par l'ADR-0002 : les modifications du téléphone envoyées à l'API Go
  plutôt que répliquées directement.
- Des volumes réalistes sur réseau mobile (4G, coupures fréquentes).

### Recommandation

1. Continuer la migration vers PouchDB sans attendre le development build.
2. Garder une copie de l'adaptateur `expo-sqlite` dans l'organisation StageOps avant de
   l'utiliser dans l'application.
3. Réévaluer l'adaptateur de craftzdog quand le development build sera disponible.
4. Avec l'équipe backend : ouvrir la passerelle de réplication et arrêter le contrat de
   l'ADR-0002.