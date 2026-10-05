# Feature Web — Export CSV opérationnel

## Problème terrain

Le régisseur suit le matériel et les incidents dans StageOps, mais doit encore partager un état vérifiable avec la production, la maintenance ou un autre service qui travaille dans un tableur. Une ressaisie manuelle crée des écarts et fait perdre du temps.

## Solution livrée

StageOps génère deux fichiers CSV à partir du workspace opérationnel courant :

- l’inventaire du parc matériel ;
- le registre des incidents avec le matériel lié.

L’action est disponible directement sur les pages **Parc matériel** et **Incidents et maintenance**, ainsi que dans **Paramètres > Export & Données**.

## User story

> En tant que régisseur général, je veux exporter l’inventaire et les incidents en CSV afin de partager un état vérifiable avec les équipes qui utilisent déjà un tableur.

## Critères couverts

- accès à l’export depuis les deux pages métier ;
- colonnes métier conformes à l’issue #21 ;
- accents conservés grâce à l’encodage UTF-8 avec BOM ;
- fichiers datés et rattachés au projet ;
- valeurs CSV échappées et formules potentielles neutralisées ;
- données issues du même workspace que l’interface ;
- tests de sérialisation, lint et build exécutables dans le frontend.

## Parcours utilisateur

1. Le régisseur consulte ou modifie un équipement ou un incident.
2. Il clique sur `Exporter CSV` dans l’en-tête de la page.
3. Le navigateur télécharge un fichier nommé avec le projet, le jeu de données et la date.
4. Le fichier s’ouvre dans Excel, LibreOffice ou Google Sheets avec les accents et les colonnes attendues.

## Démonstration courte

1. Ajouter ou modifier un équipement dans **Parc matériel**.
2. Exporter l’inventaire et retrouver cette modification dans le fichier.
3. Signaler un incident lié à cet équipement.
4. Exporter les incidents et retrouver le lien équipement, l’auteur, la priorité et le statut.

## Choix techniques

- `;` comme séparateur pour la configuration française des tableurs ;
- UTF-8 avec BOM pour l’ouverture directe dans Excel ;
- dates ISO pour éviter les ambiguïtés ;
- sérialiseur commun aux deux écrans ;
- préfixe `'` pour les cellules pouvant être interprétées comme des formules.

## Limites et suite

L’export concerne actuellement tout le workspace. L’export de la vue filtrée, les rapports PDF et les exports générés par l’API sont des évolutions distinctes. Les photos d’incident ne sont pas intégrées au CSV.

## Traçabilité

- Issue : [#21 — Exporter l’inventaire et les incidents en CSV](https://github.com/StageOps-EIP/StageOps/issues/21)
- Epic : [#12 — Exports inventaire matériel et incidents](https://github.com/StageOps-EIP/StageOps/issues/12)
- Dépôt : [StageOps-web-app](https://github.com/StageOps-EIP/StageOps-web-app)
- Documentation développeur : `EXPORT_CSV.md`
