> ⚠️ **Page template** — à compléter dès réception du benchmark M3.

## 1. Objectif
Comparer les solutions offline-first / synchronisation pour StageOps :

- **PouchDB / CouchDB**
- **WatermelonDB**
- **Ditto**

Axes :
- insertion en masse (10 000 records)
- réconciliation après déconnexion
- résolution de conflits (CRDT / stratégie de merge)
- robustesse en mode dégradé

---

## 2. Méthodologie attendue
### Scénarios
- BulkInsert 10k records
- Déconnexion 30 min puis reconnexion
- Modifications concurrentes sur mêmes entités
- Sync sur réseau instable
- Test sans Wi-Fi / avec retries

### Métriques
- temps BulkInsert
- temps de sync delta
- nb de conflits
- taux de réussite sync
- consommation CPU/RAM
- taille des payloads sync

---

## 3. Résultats (à compléter)
### Tableau synthétique
| Métrique | PouchDB/CouchDB | WatermelonDB | Ditto | Gagnant |
|---|---:|---:|---:|---|
| BulkInsert 10k | TBD | TBD | TBD | TBD |
| Réconciliation 30 min | TBD | TBD | TBD | TBD |
| Conflits résolus | TBD | TBD | TBD | TBD |
| Robustesse offline | TBD | TBD | TBD | TBD |

---

## 4. Schéma du cycle de synchronisation (à compléter)
Ajouter un schéma ou pseudo-flow :
1. lecture local state
2. création batch delta
3. envoi `batch_id`
4. validation serveur
5. merge + ack
6. récupération deltas distants
7. mise à jour cursor local

---

## 5. Analyse conflits / fiabilité (à compléter)
- stratégie de merge
- gestion des champs sensibles
- idempotence
- auditabilité des opérations

---

## 6. Conclusion M3 (à compléter)
- Choix recommandé :
- Justification :
- Risques restants :

---

## 7. Preuves
Ajouter ici :
- captures de tests de sync
- logs de réconciliation
- stress test hors réseau
- schéma technique

> Exemple de chemins :
> - `docs/images/m3/bulkinsert.png`
> - `docs/images/m3/reconciliation.png`
> - `docs/images/m3/conflicts.png`
> - `docs/images/m3/sync-diagram.png`