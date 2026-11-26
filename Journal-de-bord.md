# Journal de bord

Trace chronologique du travail réalisé sur StageOps : ce qui a été fait, les décisions, les preuves et la suite. Une entrée par session de travail ; le détail de chaque fonctionnalité est dans sa page « Feature ».

---

## 02/10/2026 — Lancement local et méthode de travail (Hugo)

**Fait**
- Reprise du projet : analyse des sept dépôts de l’organisation (Web, Backend, Mobile, principal, BenchMark, DevOps, Documentation).
- Lancement complet de la pile locale (CouchDB, API Go, frontend) avec Docker, validé sur le poste d’Hugo.
- Correctif : le `.env.example` cité par `LANCEMENT_LOCAL.md` n’existait pas (exclu par le `.gitignore`).

**Constats remontés**
- La synchronisation Mobile appelle `/sync/push` et `/sync/pull`, absentes du Backend.
- Le Web n’utilisait l’API que pour l’authentification ; incidents et matériel restaient locaux.
- Tout nouveau compte est `plateau` : aucun moyen de créer le premier régisseur général sans modifier CouchDB.
- Pas de CI Web/Mobile à cette date (ajoutée ensuite pour le Web par la PR #2) ; README Web/Mobile en partie obsolètes.

**Méthode convenue**
- Commits réguliers et petits ; branche par fonctionnalité importante ; PR relue avant fusion ; aucune fusion directe sur `main`.
- Documentation systématique dans le Wiki ; issues dans le dépôt `StageOps` avec priorité, estimation, domaine et milestone ; Project mis à jour par l’équipe.

---

## 15/10/2026 — Architecture Web (équipe)

- PR Web #2 (Shundays06, fusionnée avec l’accord d’Illan) : séparation domaine / application / infrastructure pour le workspace matériel/incidents, pages lazy, CI `npm run validate`, Node 24. Voir [Architecture Web](https://github.com/StageOps-EIP/StageOps/wiki/Architecture-Web).
- La scène 3D restait en dehors de cette architecture.

---

## 16/10/2026 — Scène 3D, conduite et rendu (Hugo)

### Architecture de la scène 3D — #26
- Scène 3D alignée sur l’architecture en couches ; corrections de « Rétablir », de l’historique saturé par les glisser, de la sauvegarde non validée ; code mort supprimé.
- [PR Web #3](https://github.com/StageOps-EIP/StageOps-web-app/pull/3) relue par Shundays06 et **fusionnée sur `main`**.
- Page : [Architecture de la scène 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Architecture-de-la-scene-3D).

### Recueil du besoin « conduite »
- Besoin d’Hugo : reproduire la conduite papier (minute, numéro de cue, entrées, lumières) sous forme de moments clés, pouvoir mettre en pause et corriger.
- Choix validés : coupe **et** progressif ; minute **et** numéro de cue ; mannequins simples et mobilier sans texture.
- Epic [#27](https://github.com/StageOps-EIP/StageOps/issues/27) et sous-issues [#28](https://github.com/StageOps-EIP/StageOps/issues/28) à [#33](https://github.com/StageOps-EIP/StageOps/issues/33) créées.

### Conduite 3D — #28 à #31
- Mannequins et mobilier, modèle de conduite et calcul de l’état à chaque instant, lecture, modification en pause.
- [PR Web #4](https://github.com/StageOps-EIP/StageOps-web-app/pull/4) — approuvée par Shundays06 le 21/10, **fusionnée sur `main` le 02/11**.
- Page : [Conduite 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Conduite-3D).

### Refonte du rendu 3D — #34
- Demande d’Hugo : refondre le moteur (lent et peu réaliste), utilisable sur tout type de PC, performances et rendu à égalité.
- Mesure avant : 2 744 appels de dessin par image et rendu permanent sur la scène de test lourde ; le nombre de lumières par pixel est le facteur dominant.
- Rendu à la demande, budget de lumières et d’ombres, niveaux Auto/Éco/Standard/HD, plateau à l’italienne, faisceaux, vues caméra.
- Après : 0 image à l’arrêt, ~200 appels de dessin par image, chunk 3D 939 Ko.
- [PR Web #5](https://github.com/StageOps-EIP/StageOps-web-app/pull/5) — **fusionnée sur `main` le 02/11** (CI verte). ADR-003 proposé.
- Page : [Rendu 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Rendu-3D).

### Revue et corrections — #35
- Shundays06 relève trois régressions (Auto qui se dégradait à 60 i/s, PNG sans effets, portée des spots simulés) et les corrige ([PR #6](https://github.com/StageOps-EIP/StageOps-web-app/pull/6), 9 tests).
- Vérification par Hugo (validation locale 74 tests, rendu et conduite dans le navigateur), approbation et **fusion dans la branche de rendu** (`84dad4b`).
- Page : [Corrections rendu 3D](https://github.com/StageOps-EIP/StageOps/wiki/Corrections-rendu-3D).

### Prochaines étapes
1. Fusionner la PR #4 sur `main`, puis la PR #5 (recibler sur `main` après #4).
2. Mesurer le rendu sur un portable de bureau sans carte graphique et sur un PC fixe ; compléter la page Rendu 3D.
3. Ajouter les issues #26 à #35 au GitHub Project et mettre à jour leurs statuts.
4. Suite de l’epic #27 : export de la conduite (#32), lien avec l’inventaire et les incidents (#33).
5. Constats du 02/10 toujours ouverts : premier compte régisseur général, routes `/sync` du Mobile, incidents Web branchés sur l’API.

---

## 02/11/2026 — Fusion de la conduite et du rendu 3D (Hugo)

**Fait**
- [PR Web #4](https://github.com/StageOps-EIP/StageOps-web-app/pull/4) (conduite 3D) fusionnée sur `main` (`02ccfd0`) après approbation de Shundays06.
- [PR Web #5](https://github.com/StageOps-EIP/StageOps-web-app/pull/5) (rendu 3D, avec les corrections de la PR #6) recentrée sur `main` puis fusionnée (`0d70257`) ; CI verte sur `main`.
- Issues #26, #28, #29, #30, #31 et #35 fermées et passées en Done dans le Project ; l’epic #27 reste ouverte (#32, #33) et l’issue #34 reste en revue jusqu’aux mesures sur PC réels.
- Pages mises à jour : [Conduite 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Conduite-3D), [Rendu 3D](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Rendu-3D), [Corrections rendu 3D](https://github.com/StageOps-EIP/StageOps/wiki/Corrections-rendu-3D).

**Intégré : refonte Rideau (Illan MASTEY)**
- Six commits d'Illan (`21cf060`, `c088d74`, `9bffc91`, `70a66e3`, `c025da6`, `f825198`) : direction artistique Rideau, thème clair unique, styles cyan retirés, en-tête commun avec signalement direct, Vue générale recentrée.
- [PR Web #7](https://github.com/StageOps-EIP/StageOps-web-app/pull/7) ouverte par Shundays06, approuvée et fusionnée sur `main` par Hugo (`97ad1c3`) ; CI verte sur la branche et sur `main` (run 41452833250).
- Captures avant/après ajoutées le 26/11 : [Refonte Rideau](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Refonte-Rideau#captures-avant--après).

**Suite**
1. Mesurer le rendu sur un portable de bureau sans carte graphique et sur un PC fixe, puis passer #34 en Done.
2. Export de la conduite (#32) et lien avec l’inventaire et les incidents (#33).
3. Constats du 02/10 toujours ouverts : premier compte régisseur général, routes `/sync` du Mobile, incidents Web branchés sur l’API.

---

## 26/11/2026 — Préparation du round 1 de tests utilisateurs (Hugo)

**Fait**
- Dossier `docs/ux/` dans le dépôt Web pour [#41](https://github.com/StageOps-EIP/StageOps/issues/41) : trois scénarios d'usage, parcours prioritaire (plateau 3D → équipement HS → incident → assignation), protocole d'une session de 30 minutes, fiche de test anonymisée, suivi des versions V0 → V3.
- Versions de référence figées : V0 = prototype `b8ae18f` (24/09), V1 = Rideau `97ad1c3` (02/11) ; 19 captures datées par version.
- Constat : la 3D n'est pas reliée à l'inventaire (#33) et un incident ne peut pas être assigné. Le protocole garde ces étapes pour mesurer ce que les testeurs attendent.
- Correction en cours de journée : la V0 avait d'abord été fixée à `0d70257`, déjà refondu ; elle est passée au prototype de septembre.

**Preuves**
- Commits `fb3689e`, `4579eb5`, `7f399f5` ; [PR Web #10](https://github.com/StageOps-EIP/StageOps-web-app/pull/10) en relecture ; CI verte sur les trois pushes.
- `npm run validate` (Node 24) : 74 tests, lint, types, build ; [validate.txt](https://raw.githubusercontent.com/wiki/StageOps-EIP/StageOps/images/preuves/2026-11-26-tests-utilisateurs/validate.txt).
- Captures V0 / V1 : [Tests utilisateurs Web](https://github.com/StageOps-EIP/StageOps/wiki/Tests-utilisateurs-Web).

**Suite**
1. Relecture et fusion de la PR #10.
2. Choisir l'accès des testeurs (URL de prévisualisation ou contrôle à distance), puis mener au moins trois sessions.
3. Ouvrir une issue par difficulté observée ; prévoir un champ d'assignation d'incident si les tests le confirment.
