# Audit interne des parcours Web — 23 novembre 2026

Inspection du frontend Web sur la branche `feat/rideau-design`, dans un navigateur de bureau, et lecture du code des pages principales. Ce document n'est **pas** un test auprès d'un professionnel ; les constats et priorités restent à confronter à des utilisateurs.

## Ce qui fonctionne déjà

- Identité Rideau claire et cohérente sur le tableau de bord, les incidents et le parc matériel : fond clair, texte sombre, pourpre pour les actions et statuts explicitement libellés.
- Navigation stable entre vue générale, plateau 3D, matériel, conducteur, incidents et équipe.
- Accès direct au formulaire d'incident depuis l'en-tête, et liens depuis la vue générale vers les incidents et le matériel.
- Recherche et filtres du parc matériel ; vues Kanban et liste des incidents ; stockage local du workspace matériel/incidents.

## Priorités constatées

| Priorité | Constat vérifié | Conséquence pour l'utilisateur | Suite proposée |
| --- | --- | --- | --- |
| P0 | La vue générale présente `Hamlet`, le 11 février 2026, comme « production sélectionnée » ; le conducteur nomme les dates de février « prochains événements ». L'en-tête mobile affiche aussi `Hamlet` en dur. | L'utilisateur peut croire consulter la production courante alors qu'il s'agit d'un scénario d'exemple ancien. | Afficher clairement « scénario de démonstration » et la date du jeu de données ; ne plus appeler « prochains » des événements passés ; lier l'en-tête au contexte réellement sélectionné. La source commune des événements et de l'équipe relève aussi de [#25](https://github.com/StageOps-EIP/StageOps/issues/25). |
| P1 | La fiche d'un équipement hors service conseille de créer un incident, mais ne montre pas l'incident déjà lié et ne donne pas d'action directe vers celui-ci. | Le régisseur doit chercher ailleurs et risque de créer un doublon. | Afficher les incidents associés, ouvrir l'incident existant et proposer « Signaler un incident pour cet équipement » seulement comme action distincte. |
| P1 | La production, le conducteur, le plateau 3D et l'inventaire ne forment pas encore un parcours continu : la vue générale prend le premier événement d'exemple, et le plateau est une scène locale sans rattachement explicite à cette production. | Difficile de savoir ce qui appartient à quelle représentation ou de passer du planning au plateau pertinent. | Choisir et conserver une production active ; relier le contexte affiché aux données du conducteur et de la scène. Le lien scène/inventaire est déjà suivi en [#33](https://github.com/StageOps-EIP/StageOps/issues/33). |
| P2 | Le grand bloc de production occupe beaucoup de hauteur avant la liste « À traiter maintenant ». | Sur un écran moins haut, les incidents urgents peuvent descendre sous la première zone visible. | Réduire ce bloc, rendre l'incident critique et son action immédiatement visibles, puis vérifier la hiérarchie sur ordinateur portable et mobile. |

## Parcours à tester en premier avec un professionnel

**Régisseur général : traiter un incident lié à un équipement.**

1. Depuis la vue générale, identifier le problème le plus urgent et la production concernée.
2. Ouvrir l'incident, puis retrouver la fiche du matériel associé et son état.
3. Mettre l'incident en cours ou le résoudre, puis vérifier que l'état du matériel et la vue générale restent cohérents.

Observer où la personne hésite, ce qu'elle croit être enregistré, le temps nécessaire et les informations manquantes. Après correction, refaire le même parcours sans guider la personne. Ce scénario permet de vérifier la valeur de l'app au-delà de la seule esthétique.

## Parcours suivants

- **Technicien sur le terrain** : signaler rapidement un incident depuis un téléphone, choisir le matériel concerné, retrouver le signalement après navigation ou rechargement.
- **Préparation d'une représentation** : choisir une production dans le conducteur, ouvrir son plateau, consulter la conduite, puis revenir au planning sans perdre le contexte.

## Direction visuelle proposée

Conserver les couleurs et la typographie Rideau. Prioriser les états métier et les actions : nom de la production active, incidents critiques, statut du matériel, puis détails de préparation. Les étiquettes « local » et « démonstration » doivent être compréhensibles sans connaître l'architecture technique. Les mêmes libellés et actions doivent se retrouver sur ordinateur et sur téléphone.

## État de validation

Inspection bureau et lecture du code effectuées ; aucune observation auprès d'un professionnel, aucune mesure mobile réelle et aucune correction produit livrée dans cet audit.
