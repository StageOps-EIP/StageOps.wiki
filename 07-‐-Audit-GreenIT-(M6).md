## 1. Objectif
Évaluer la sobriété numérique de StageOps à partir de :
- la **taille des bundles frontend**
- le **temps de chargement / parse**
- la **consommation backend** (RAM, efficacité)
- les **volumes de transferts** (sync offline-first)
- la stratégie de **deltas** (vs full sync)

---

## 2. Constat GreenIT — Frontend (M1)

## 2.1 Données benchmark 3D (M1)
### Bundle (gzippé)
- **Three.js** : ~168 kB
- **Babylon.js** : ~1 400 kB
- **PlayCanvas** : ~300 kB

### Temps de chargement (4G simulée)
- **Three.js** : TTI ~1,2 s ; FCP ~0,9 s
- **Babylon.js** : TTI ~3,1 s ; FCP ~2,4 s
- **PlayCanvas** : TTI ~1,5 s ; FCP ~1,1 s

---

## 2.2 Lecture GreenIT
Un bundle plus lourd implique :
- plus de données réseau
- plus de parse JS
- plus de CPU côté client
- plus de batterie sur mobile
- expérience dégradée en réseau limité

👉 Dans le périmètre testé :
- **Three.js** est le plus sobre (poids + TTI)
- Babylon.js est **~8,3×** plus lourd que Three.js sur le scénario benchmarké

---

## 2.3 Conclusion GreenIT Front
✅ **Choix sobre recommandé : Three.js (+ R3F si React)**  
⚠️ Babylon.js uniquement si les fonctionnalités moteur complètes justifient ce coût (physics/LOD/XR/culling natif)

---

## 3. Constat GreenIT — Backend (M4)

## 3.1 Données benchmark backend (M4)
- **Go Fiber** : ~204,77 MB
- **Rust Actix** : ~207,33 MB
- **Rust Axum** : ~207,44 MB
- **Go Gin** : ~216,75 MB
- **Node Fastify** : ~258,42 MB
- **Node Express** : ~311,34 MB

Taux d’échec observé :
- **0%** (tous frameworks testés)

---

## 3.2 Lecture GreenIT
À charge comparable :
- **Node Express** consomme nettement plus de ressources
- **Go Fiber / Rust Actix-Axum** sont plus efficaces
- **Fastify** est une amélioration notable côté Node

👉 Impact attendu (multi-théâtres) :
- moins de RAM = moins de serveurs/containers
- moins de coût infra
- moindre impact énergétique indirect

---

## 3.3 Conclusion GreenIT Backend
✅ **Choix sobre recommandé : Go Fiber** (ou Rust selon expertise)
✅ **Compromis JS acceptable : Fastify**
❌ **Express** moins favorable sur la sobriété infra à charge équivalente

---

## 4. Point clé GreenIT — Stratégie de synchronisation (offline-first)

## 4.1 Pourquoi c’est le point le plus important
Dans StageOps, l’impact GreenIT principal ne vient pas seulement du framework, mais de :
- **combien de données on échange**
- **à quelle fréquence**
- **si on resynchronise tout ou seulement les changements**

### Anti-pattern à éviter : Full Sync fréquent
- gaspille bande passante
- augmente CPU client/serveur
- augmente batterie
- augmente les conflits potentiels

---

## 4.2 Recommandation obligatoire : Sync par deltas
Le client et le serveur n’échangent **que les changements** depuis le dernier point de contrôle.

### Mise en œuvre avec PouchDB / CouchDB
La réplication PouchDB ↔ CouchDB retenue par le projet fournit ces mécanismes :

| Besoin | Mécanisme PouchDB / CouchDB |
|---|---|
| Reprendre depuis la dernière synchronisation | point de contrôle `_local` + `_changes?since=…` |
| Ne transférer que ce qui manque | `_revs_diff`, puis `_bulk_get` / `_bulk_docs` |
| Idempotence | identifiant de révision (`_rev`) : renvoyer une révision connue ne crée pas de doublon |
| Version de chaque entité | arbre de révisions du document |
| Suppression | document marqué `_deleted` |

État au 15/10/2026 : non implémenté, voir [Migration PouchDB / CouchDB](https://github.com/StageOps-EIP/StageOps/wiki/Migration-PouchDB-CouchDB).

---

## 4.3 Bonnes pratiques GreenIT pour la sync
- ✅ Delta sync uniquement
- ✅ Compression (`gzip` / `br`)
- ✅ Pagination des lots
- ✅ Retry avec backoff exponentiel
- ✅ Sync déclenchée par événements (pas de polling agressif)
- ✅ DTO minimal (pas de champs inutiles)
- ✅ Upload médias différé si réseau faible
- ✅ Compression images/preuves

---

## 5. KPI GreenIT à suivre

### 5.1 KPI Front
Mesure actuelle du build Web ([Architecture Web](https://github.com/StageOps-EIP/StageOps/wiki/Architecture-Web)) : entrée JS de 292 Ko et chunk 3D chargé à la demande de 986 Ko (minifiés, non gzippés). Ces chiffres ne sont pas comparables aux ~168 kB gzippés du benchmark M1, mesurés sur une scène de test minimale.

Mise à jour du 16/10/2026 avec la refonte du rendu ([Rendu 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Rendu-3D), PR #5, en revue) : chunk 3D ramené à 939 Ko, post-traitement (68 Ko) et reflets HD (54 Ko) chargés seulement s’ils sont activés. Surtout, la 3D ne calcule **plus aucune image à l’arrêt** (rendu à la demande, contre ~60 images/s en continu auparavant) et le niveau **Éco** (sans ombres ni effets, 4 lumières temps réel) vise les postes modestes. Sur la scène de test lourde : 2 744 → ~200 appels de dessin par image. Indicateur à suivre : images calculées par seconde à l’arrêt (objectif 0).

- Budget JS (kB gzippés) par écran
- TTI (4G simulée)
- FCP
- Temps de parse JS

### 5.2 KPI Backend
- Bytes / request (moyenne, p95)
- RAM / service
- Latence p95 / p99
- RPS / CPU
- Taux d’échec (%)

### 5.3 KPI Sync Offline-first
- **Delta ratio** = données delta / données full
- Bytes sync / intervention
- Taille moyenne des payloads sync
- Nb de conflits / jour
- Taux de retries réseau

---

## 6. EcoIndex (cadrage)
> Note : les captures fournies permettent une analyse GreenIT technique solide (bundle, TTI, ressources), mais pas encore un score EcoIndex mesuré sur les pages finales.

### Plan de mesure EcoIndex (à exécuter en intégration)
Mesurer au minimum :
- page d’accueil
- écran inventaire
- écran intervention
- écran sync / rapport
- vue 3D (si présente)

### Méthode
1. Mesurer EcoIndex
2. Corréler avec :
   - poids JS/CSS
   - nb de requêtes réseau
   - taille DOM
3. Fixer des budgets par page
4. Re-mesurer après optimisations (lazy loading, deltas, compression)

---

## 7. Conclusion GreenIT
La sobriété de StageOps dépend de trois leviers :
1. **Frontend léger** (Three.js > Babylon.js dans le benchmark)
2. **Backend efficace** (Go Fiber / Rust > Express)
3. **Sync delta** bien conçue (facteur n°1 dans l’usage terrain)

👉 La stratégie GreenIT n’est pas un “bonus”, c’est une **condition de robustesse terrain** (réseau, batterie, UX).