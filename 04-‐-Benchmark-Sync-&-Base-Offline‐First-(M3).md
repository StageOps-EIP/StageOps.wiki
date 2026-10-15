> ⚠️ **Statut : protocole rédigé, mesures à réaliser.** La réplication PouchDB ↔ CouchDB n'est pas encore implémentée ; voir [Migration PouchDB / CouchDB](https://github.com/StageOps-EIP/StageOps/wiki/Migration-PouchDB-CouchDB).

## 1. Objectif
StageOps a retenu **PouchDB** (base locale Web et Mobile) et **CouchDB** (base serveur) pour le fonctionnement offline-first. Ce benchmark **valide** ce choix sur les contraintes terrain identifiées par l'audit fonctionnel (M5) : zones blanches, réseau instable, travail simultané de plusieurs techniciens.

Axes :
- insertion en masse (10 000 documents)
- réconciliation après déconnexion
- détection et résolution des conflits
- robustesse en mode dégradé

### Alternatives considérées
**WatermelonDB** et **Ditto** ont été envisagés lors du cadrage. Ils n'ont pas été mesurés. PouchDB/CouchDB a été retenu pour sa réplication native avec la base serveur CouchDB déjà utilisée par l'API Go.

---

## 2. Méthodologie
### Scénarios
- BulkInsert de 10 000 documents dans PouchDB (Web et Mobile)
- Déconnexion de 30 min avec modifications locales, puis reconnexion
- Modifications concurrentes du même document sur deux appareils hors ligne
- Réplication sur réseau instable (coupures, latence élevée)
- Reprise de réplication interrompue en cours de transfert

### Environnements
- Web : navigateur de bureau, PouchDB sur IndexedDB
- Mobile : appareil Android réel, build de développement Expo, PouchDB sur SQLite
- Serveur : CouchDB derrière l'API de réplication Go, configuration du déploiement VPS

### Métriques
- temps BulkInsert
- temps de réplication après reconnexion
- volume transféré (octets) comparé au volume total des documents
- nombre de conflits détectés et résolus
- taux de réussite de la réplication
- consommation CPU / RAM côté client

---

## 3. Résultats (à mesurer)
| Métrique | Web (IndexedDB) | Mobile (SQLite) | Seuil d'acceptation |
|---|---:|---:|---|
| BulkInsert 10k | — | — | à fixer en équipe |
| Réplication après 30 min hors ligne | — | — | à fixer en équipe |
| Volume transféré / volume total | — | — | à fixer en équipe |
| Conflits détectés / provoqués | — | — | 100 % |
| Données perdues | — | — | 0 |

---

## 4. Cycle de réplication PouchDB ↔ CouchDB
1. le client lit son dernier point de contrôle (document `_local`) ;
2. il demande au serveur les changements depuis ce point (`_changes?since=…`) ;
3. il compare les révisions avec `_revs_diff` et ne télécharge que celles qui lui manquent (`_bulk_get`) ;
4. il envoie ses propres révisions manquantes côté serveur (`_bulk_docs`) ;
5. il enregistre le nouveau point de contrôle ;
6. en mode `live`, il reste à l'écoute du flux de changements ; avec `retry`, il reprend automatiquement après une coupure.

Une réplication interrompue reprend au dernier point de contrôle. Renvoyer une révision déjà connue ne crée pas de doublon : c'est ce qui rend la réplication idempotente (menace S3 de l'audit sécurité).

---

## 5. Conflits et fiabilité
- **Détection** : deux modifications concurrentes du même document produisent deux révisions ; CouchDB choisit un gagnant déterministe et conserve l'autre dans `_conflicts`.
- **Résolution** : applicative, par type de document. Les règles restent à définir, par exemple pour un incident modifié sur deux appareils.
- **Champs sensibles** : utilisateurs, permissions, audit et patch DMX ne sont pas répliqués ; ils passent par les routes REST validées par Go.
- **Auditabilité** : chaque révision est conservée jusqu'à compaction ; le journal d'audit du backend reste la trace de référence.

---

## 6. Conclusion M3 (après mesures)
- Choix : PouchDB / CouchDB (décision projet, [ADR-0001](https://github.com/StageOps-EIP/StageOps-backend/blob/chore/vps-deployment/docs/adr/0001-go-fiber-pouchdb-couchdb.md))
- Validation : à compléter avec les résultats de la section 3
- Risques restants : PouchDB sur React Native, règles de résolution des conflits, absence de chiffrement local

---

## 7. Preuves
Ajouter ici :
- captures et logs des scénarios de la section 2
- volume réseau mesuré pendant la réplication
- cas de conflit provoqué et sa résolution
- schéma technique
