## 1. Objectif
Comparer les frameworks backend pour l’architecture API StageOps (multi-théâtres) :

- **Node.js** : Express / Fastify
- **Go** : Fiber / Gin
- **Rust** : Actix / Axum

Axes :
- **RPS** (requêtes/seconde)
- **latence** (moyenne, P95)
- **consommation RAM**
- **fiabilité** (taux d’échec)

---

## 2. Méthodologie
- **Outil** : k6
- **Environnement** : Docker
- **Contraintes de test** : 2 vCPU, 512 MB RAM par container
- **Durée** : ~12 minutes par service
- **Objectif** : comparer débit et stabilité dans un scénario multi-théâtres

### Limite du protocole
Tous les frameworks ont absorbé une charge quasi identique (environ 1 150 à 1 180 RPS). Le générateur de charge imposait donc le débit : le test compare la **latence**, la **RAM** et la **fiabilité** à charge égale, mais ne mesure pas la capacité maximale de chaque framework. Les écarts de RPS du tableau (moins de 3 %) ne permettent pas de classer les frameworks sur le débit.

Pour mesurer une capacité maximale, relancer k6 avec l'exécuteur `ramping-arrival-rate` en augmentant la charge jusqu'à ce que la P95 dépasse un seuil fixé à l'avance ou que des erreurs apparaissent.

---

## 3. Résultats (test principal)

### Classement global
Le classement repose sur la latence, la RAM et la fiabilité ; le RPS est donné pour information (voir la limite du protocole).

| Rang | Framework | RPS | Latence Moy. | P95 | RAM | Score |
|------|-----------|-----|--------------|-----|-----|-------|
| 🥇 | **Go Fiber** | **1,173.52** | **0.28 ms** | **0.52 ms** | 204.77 MB | ⭐⭐⭐⭐⭐ |
| 🥈 | **Rust Actix** | **1,153.38** | **0.27 ms** | **0.53 ms** | 207.33 MB | ⭐⭐⭐⭐⭐ |
| 🥉 | **Rust Axum** | **1,153.60** | **0.29 ms** | **0.52 ms** | 207.44 MB | ⭐⭐⭐⭐⭐ |
| 4 | **Node.js Fastify** | 1,169.21 | 0.32 ms | 0.55 ms | 258.42 MB | ⭐⭐⭐⭐ |
| 5 | **Go Gin** | 1,162.30 | 0.35 ms | 0.70 ms | 216.75 MB | ⭐⭐⭐⭐ |
| 6 | **Node.js Express** | 1,181.10 | 0.41 ms | 0.81 ms | 311.34 MB | ⭐⭐⭐ |

---

## 4. Analyse détaillée

### 🥇 Go Fiber — Gagnant global
**Points forts**
- meilleur compromis latence / mémoire à charge égale
- latence très faible (P95 la plus basse, à égalité avec Axum)
- consommation mémoire la plus faible du benchmark
- 0% d’échecs

**Lecture architecture**
- excellent compromis pour API multi-théâtres
- très bon candidat production

---

### 🥈 Rust Actix — Champion latence moyenne
**Points forts**
- meilleure latence moyenne
- très bonne fiabilité
- très bonne empreinte mémoire

**Lecture architecture**
- très pertinent pour endpoints critiques / charge élevée
- plus exigeant côté expertise équipe

---

### 🥉 Rust Axum — Très proche d’Actix
**Points forts**
- performances de haut niveau
- bonne ergonomie (écosystème Tokio)
- fiabilité solide

---

### Node.js Fastify — Meilleur choix côté Node
**Points forts**
- bien meilleur qu’Express
- performances proches de Go
- bon compromis si équipe JavaScript

---

### Go Gin — Solide et mature
**Points forts**
- bonnes performances
- framework stable et largement utilisé

---

### Node.js Express — Standard mais plus coûteux
**Observations**
- RPS équivalent aux autres, mais latence moins bonne (P95 plus lente)
- RAM la plus élevée du benchmark
- moins prévisible sous charge

👉 **Conclusion** : Express reste pratique pour MVP/outillage, mais moins adapté à la prod optimisée.

---

## 5. Recommandation M4

### Choix recommandé
✅ **Go Fiber**

### Pourquoi
- meilleur équilibre latence / RAM à charge égale
- 0% d’échecs
- cohérent avec une stratégie de scalabilité multi-théâtres
- cohérent avec la démarche GreenIT (moins de ressources)

### Alternatives
- **Rust Actix / Axum** : si priorité absolue à la perf/latence
- **Node Fastify** : si contrainte forte sur l’écosystème JavaScript

---

## 6. Matrice de décision (synthèse)
| Cas d’usage | Framework recommandé | Justification |
|---|---|---|
| Production générale | **Go Fiber** | Meilleur équilibre performance/simplicité |
| Performance extrême | Rust Actix | Meilleure latence moyenne |
| Équipe JavaScript pure | Node.js Fastify | Très bon niveau sans changer de stack |
| Budget serveur limité | Rust / Go | Meilleure efficacité RAM |
| MVP / prototypage rapide | Node.js Express | Écosystème mature |

---

## 7. Points notables issus des graphes
- **Taux d’échec = 0%** sur tous les services testés
- **Latence** : Go/Rust dominent en moyenne et P95
- **Débit** : tous les frameworks ont tenu la même charge ; le test ne les départage pas sur la capacité maximale
- **Fiabilité** : aucune erreur critique relevée sur les runs fournis

---

## 8. Preuves (captures)
Ajouter les captures du benchmark backend, par exemple :
- comparaison du débit (throughput)
- comparaison des latences
- matrice de performance
- taux d’échec
- vue d’ensemble complète

> Exemple de chemins (à adapter) :
> - `docs/images/m4/throughput_comparison.png`
> - `docs/images/m4/latency_comparison.png`
> - `docs/images/m4/performance_matrix.png`
> - `docs/images/m4/failure_rate.png`
> - `docs/images/m4/comprehensive_comparison.png`