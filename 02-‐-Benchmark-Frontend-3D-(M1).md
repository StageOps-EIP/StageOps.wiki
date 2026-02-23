## 1. Objectif
Comparer **Three.js**, **Babylon.js** et **PlayCanvas** pour guider le choix du moteur 3D web dans StageOps.

Axes comparés :
- performances brutes (FPS)
- poids du bundle et temps de chargement
- intégration React / Developer Experience (DX)

---

## 2. Méthodologie (résumé)
### Protocole performances
- Scènes : **1k / 10k / 100k / 1M** instances
- Géométrie : cubes PBR + lumières dynamiques
- WebGL2 (référence) + WebGPU (comparatif)
- Résolution : 1920×1080
- Stress test interactif en temps réel

### Protocole bundle
- Mesure bundle minifié + gzippé
- Scénario : scène PBR basique (mesh + lumière + caméra)
- Temps de chargement simulé en **4G** (throttle DevTools)

---

## 3. Résultats FPS (scènes lourdes)

### WebGL 2
| Instances | Three.js | Babylon.js | PlayCanvas |
|---:|:---:|:---:|:---:|
| 1 000 | **60** ✅ | 60 | 60 |
| 10 000 | **60** ✅ | 52–55 | 30–38 |
| 100 000 | **42–48** ✅ | 28–32 | 4–8 |
| 1 000 000 | **15–20** ✅ | 6–10 | <1 ❌ |

### WebGPU
| Instances | Three.js | Babylon.js | PlayCanvas |
|---:|:---:|:---:|:---:|
| 1 000 | 60 | 60 | 60 |
| 10 000 | **60** ✅ | 58 | 42–48 |
| 100 000 | **52–58** ✅ | 40–45 | 10–15 |
| 1 000 000 | **28–35** ✅ | 12–18 | 2–4 |

---

## 4. Analyse par moteur

### Three.js — Champion de la performance brute
**Points forts**
- `InstancedMesh` très efficace (jusqu’à **1 draw call**)
- meilleur FPS à toutes les échelles
- renderer léger (peu d’overhead)
- très bon support WebGPU
- excellent avec **React Three Fiber**

**Limites**
- culling/LOD moins automatiques
- optimisation plus “à la main” sur gros projets complexes

---

### Babylon.js — Moteur complet, plus lourd
**Points forts**
- moteur de jeu complet (culling, LOD, physics, XR, optimizer)
- `thinInstances` performantes mais plus d’overhead
- pertinent pour jeux / scènes complexes

**Limites**
- FPS inférieurs sur instancing pur
- bundle plus lourd
- DX React correcte mais moins mature que R3F

---

### PlayCanvas — Mobile-friendly mais limité en instancing code
**Points forts**
- runtime léger (~300 kB)
- bon positionnement mobile
- éditeur cloud collaboratif

**Limites**
- pas d’API d’instancing programmatique native équivalente
- moins adapté aux scènes très denses (100k+)
- pas de wrapper React officiel mature

---

## 5. Bundle & Temps de chargement

### Taille bundle (minifié + gzippé)
| Moteur | Taille | Ratio vs Three.js |
|:---|:---:|:---:|
| **Three.js** | **~168 kB** | **1×** |
| **Babylon.js** | **~1 400 kB** | **~8.3×** |
| **PlayCanvas** | ~300 kB | ~1.8× |

### Temps de chargement (4G simulée)
| Moteur | Parse JS | TTI | FCP |
|:---|:---:|:---:|:---:|
| **Three.js** | ~80 ms | **~1,2 s** | ~0,9 s |
| **Babylon.js** | ~320 ms | **~3,1 s** | ~2,4 s |
| **PlayCanvas** | ~110 ms | **~1,5 s** | ~1,1 s |

👉 **Conclusion bundle/TTI** : Three.js est nettement plus favorable (perf web + sobriété).

---

## 6. Écosystème React & DX

### R3F vs react-babylonjs (synthèse)
| Critère | React Three Fiber | react-babylonjs |
|---|---|---|
| Maturité | ✅ Très mature | ⚠️ Correcte |
| Communauté | ✅ Large | ⚠️ Plus réduite |
| Syntaxe JSX | ✅ Idiomatique | ⚠️ Plus verbeuse |
| Helpers | ✅ `drei` (100+) | ❌ Très limité |
| DX React | ✅ Excellente | ⚠️ Plus “engine-first” |

---

## 7. Recommandation M1
### Choix recommandé (cas StageOps / web interactif)
✅ **Three.js + React Three Fiber**

### Cas où Babylon.js reste pertinent
- jeu web complexe
- simulation industrielle
- besoin fort en physics / LOD / XR / culling intégré

### Cas PlayCanvas
- mobile-first orienté éditeur cloud
- usages moins adaptés à l’instancing massif en code

---

## 8. Preuves (captures / dashboard)
Ajouter ici les captures du benchmark frontend 3D, par exemple :
- Stress test interactif (instances, FPS, draw calls)
- Graphiques FPS (WebGL2 / WebGPU)
- Bundle & chargement
- Comparaison DX React
- Conclusion & recommandations

> Exemple de chemins (à adapter) :
> - `docs/images/m1/stress-test.png`
> - `docs/images/m1/fps-webgl2-webgpu.png`
> - `docs/images/m1/bundle-tti.png`
> - `docs/images/m1/react-dx.png`
> - `docs/images/m1/conclusion.png`