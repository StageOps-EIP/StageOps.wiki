# 06 - Audit Sécurité (M6)

## 1. Objectif
Identifier les risques de sécurité majeurs de StageOps dans un contexte :
- **terrain / mobilité**
- **offline-first**
- **sync de données**
- **multi-utilisateurs / multi-théâtres**

Périmètre principal :
- **corruption de données**
- **fuite d’inventaire**
- résilience des flux de synchronisation

---

## 2. Méthode
Approche utilisée :
- Threat Modeling orienté **actifs**
- Scénarios d’abus réalistes (terrain)
- Évaluation **Impact × Probabilité**
- Plan de mitigation priorisé (**P0 / P1 / P2**)

---

## 3. Actifs critiques à protéger
1. **Inventaire matériel** (références, disponibilité, localisation)
2. **Historique incidents / maintenance**
3. **Données d’intervention** (preuves, commentaires, statuts)
4. **Comptes utilisateurs & rôles**
5. **Exports** (PDF / CSV / rapports)
6. **Journal d’audit** (traçabilité)
7. **Données locales offline** (mobile/tablette)

---

## 4. Threat Modeling — Registre des menaces

### A. Corruption de données (sync / offline)

| ID | Menace | Scénario | Impact | Probabilité | Niveau | Mesures |
|---|---|---|---|---|---|---|
| S1 | Écrasement lors de synchro | Deux techniciens modifient le même item hors ligne | Perte de données / incohérences | Élevée | **Critique** | Versionnage, détection de conflits, UI de résolution |
| S2 | Payload sync altéré | Bug client/API envoie un batch corrompu | Corruption en base | Moyenne | **Élevé** | Validation schéma stricte, transactions, checksum |
| S3 | Replay de sync | Même batch renvoyé plusieurs fois (réseau instable) | Duplicats / états faux | Moyenne | **Élevé** | Idempotence (`batch_id`), anti-rejeu |
| S4 | Incompatibilité de schéma | Client ancien envoie format obsolète | Données invalides / erreurs | Moyenne | **Élevé** | Version de protocole, compatibilité ascendante |
| S5 | Merge conflict mal géré | Algorithme de merge incorrect | Historique non fiable | Moyenne | **Élevé** | Tests dédiés, audit log, revue des conflits |
| S6 | Modif non tracée | Action admin/API non journalisée | Absence de traçabilité | Moyenne | **Moyen** | Journal d’audit immuable |

---

### B. Fuite d’inventaire / accès non autorisé

| ID | Menace | Scénario | Impact | Probabilité | Niveau | Mesures |
|---|---|---|---|---|---|---|
| F1 | Appareil perdu/volé | Tablette technicien avec données locales | Fuite d’inventaire + incidents | Élevée | **Critique** | Chiffrement local, PIN/biométrie, session courte, effacement distant |
| F2 | RBAC insuffisant | Utilisateur accède à des données non autorisées | Fuite interne | Élevée | **Critique** | RBAC strict (rôle + périmètre théâtre) |
| F3 | Exports non contrôlés | CSV/PDF partagés hors cadre | Fuite externe | Moyenne | **Élevé** | Permissions export, logs d’export, watermark |
| F4 | API trop bavarde | Endpoint expose trop de champs | Sur-exposition | Moyenne | **Élevé** | DTO ciblés, filtrage des champs |
| F5 | Logs sensibles | Données inventaire dans les logs | Fuite via logs | Moyenne | **Moyen** | Redaction/masking, niveaux de logs |
| F6 | Secrets exposés | Clés/API tokens commitées | Compromission système | Moyenne | **Élevé** | Secret manager, rotation, scan CI |

---

### C. Réseau / mobilité (contexte théâtre)

| ID | Menace | Scénario | Impact | Probabilité | Niveau | Mesures |
|---|---|---|---|---|---|---|
| R1 | MITM sur réseau local | Wi-Fi peu maîtrisé | Interception/modification des flux | Moyenne | **Élevé** | HTTPS/TLS, tokens courts, pinning si mobile |
| R2 | Sync interrompue | Déconnexion pendant batch | États partiels / incohérences | Élevée | **Élevé** | Sync transactionnelle, reprise sur erreur |
| R3 | Pic de charge au montage | Beaucoup de clients en même temps | Timeouts / lenteur | Moyenne | **Moyen** | Rate limiting, retry backoff, monitoring |

---

## 5. Mesures prioritaires (plan d’action)

### P0 — Obligatoire avant déploiement terrain
- ✅ **RBAC strict** (rôles + périmètres)
- ✅ **Chiffrement local** des données offline (mobile/tablette)
- ✅ **HTTPS partout** + tokens courts
- ✅ **Sync idempotente** (`batch_id`, `operation_id`)
- ✅ **Versionnage des enregistrements** + détection de conflits
- ✅ **Journal d’audit** (traçabilité des modifications)
- ✅ **Validation stricte des payloads** (schémas)
- ✅ **Sauvegardes + restauration testée**

### P1 — Fortement recommandé
- 🔶 Politique d’exports (permissions + logs + watermark)
- 🔶 Redaction des logs (pas de données sensibles)
- 🔶 Rotation de secrets + scan CI/CD
- 🔶 Monitoring des conflits de sync et accès refusés

### P2 — Durcissement
- 🔹 Pentest / audit externe
- 🔹 Exercice de crise (appareil perdu, base corrompue)
- 🔹 Détection d’anomalies (exports volumineux)

---

## 6. Checklist sécurité avant pilote terrain
- [ ] RBAC testé par rôle
- [ ] Données locales chiffrées
- [ ] JWT/tokens configurés (durée courte)
- [ ] Sync idempotente implémentée
- [ ] Conflits gérés + UI de résolution
- [ ] Journal d’audit activé
- [ ] Sauvegarde + procédure de restore validées
- [ ] Logs redacted
- [ ] Exports protégés

---

## 7. Conclusion sécurité
Le risque principal de StageOps n’est pas uniquement “l’intrusion externe”, mais surtout :
1. la **corruption de données** en mode offline/sync
2. la **fuite d’inventaire** via appareil perdu, mauvais RBAC ou exports trop ouverts

La stratégie de sécurité doit donc être centrée sur :
- **fiabilité de la sync**
- **contrôle d’accès**
- **chiffrement local**
- **traçabilité**