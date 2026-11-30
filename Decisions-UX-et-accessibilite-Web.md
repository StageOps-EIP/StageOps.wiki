# Décisions UX et accessibilité Web

## État et périmètre

Ces décisions concernent l'interface Web de régie. Elles sont proposées dans [la PR Web #9](https://github.com/StageOps-EIP/StageOps-web-app/pull/9), ouverte en relecture et construite sur [la PR Web #8](https://github.com/StageOps-EIP/StageOps-web-app/pull/8). Mathieu a été sollicité pour relire le parcours et les vérifications restantes. Ces changements ne sont pas encore intégrés à `main`. Le plateau 3D et les modèles métier ne sont pas modifiés.

Le suivi est réparti entre [#39 — hiérarchie et navigation](https://github.com/StageOps-EIP/StageOps/issues/39), [#40 — accessibilité des contrôles](https://github.com/StageOps-EIP/StageOps/issues/40), [#42 — inscription fidèle aux données enregistrées](https://github.com/StageOps-EIP/StageOps/issues/42) et [#41 — tests auprès de personnes extérieures](https://github.com/StageOps-EIP/StageOps/issues/41). La dernière tâche reste ouverte tant que de vrais essais n'ont pas eu lieu.

## Historique des choix

| Version | Choix conservés ou proposés | Raison |
| --- | --- | --- |
| Rideau initial | Identité pourpre, or et ivoire ; interface claire ; DM Sans pour le travail, Fraunces pour le logo. | Garder l'identité de l'équipe et une surface de régie lisible. Voir [la direction artistique](https://github.com/StageOps-EIP/StageOps/wiki/Direction-artistique) et [la refonte Rideau](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Refonte-Rideau). |
| Parcours liés, PR Web #8 | Scénario fictif nommé ; accès direct au signalement ; navigation entre un matériel et ses incidents. | Éviter de présenter les données d'exemple comme des données réelles et raccourcir le parcours de suivi. |
| Hiérarchie UX 2, PR Web #9 | Incident actif prioritaire en tête, matériel à contrôler ensuite, programme d'exemple plus bas ; incidents en liste par défaut, triés par activité, gravité et récence. | Une personne en régie doit repérer quoi traiter avant de lire le programme. Le Kanban reste accessible pour suivre les statuts. |
| Accessibilité UX 2, PR Web #9 | Quatre raccourcis mobiles avec pictogramme et nom ; tableau matériel allégé ; formulaires ordonnés et erreurs liées aux champs ; focus visible et restitué après fermeture. | Réduire la densité, rendre les actions prévisibles au clavier et compréhensibles sans code couleur seul. |
| Accès et contrôles UX 3, PR Web #9 | Connexion compacte sur téléphone ; inscription sur un écran avec e-mail, mot de passe et confirmation ; libellés et erreurs liés aux champs ; bordures des contrôles renforcées. | Afficher les champs sans long décor préalable, guider la correction des erreurs, et éviter de demander des informations de profil que l'API ne conserve pas. |
| Suivi d'incident UX 4, PR Web #9 | Année visible pour les dates anciennes dans les listes ; date et heure complètes dans la fiche et l'historique ; lien vers le matériel réparti sur deux lignes sur téléphone. | Éviter toute ambiguïté entre scénarios de dates différentes et garder l'action lisible à largeur réduite. |

## Règles de mise en page

1. **Une priorité par écran.** La vue générale montre d'abord l'incident actif le plus grave. Les autres incidents actifs, l'état du parc, la note sur le scénario fictif, le programme et la fiche de production suivent dans cet ordre. Le badge « Démo » reste visible en haut de l'écran mobile. Les matériels hors service précèdent ceux en réparation ou à vérifier.
2. **Libellés orientés action.** « Ouvrir le suivi » et « Ouvrir le parc matériel » mènent aux écrans concernés. Les chiffres, états et dates sont accompagnés de mots compréhensibles.
3. **Densité adaptée au support.** Le tableau matériel comporte six colonnes sur grand écran ; les cartes mobiles montrent le nom entier, le lieu, l'état et le code QR sans tronquer le statut. Les lignes d'incident donnent toute la largeur au titre, puis placent les statuts en dessous. L'action principale précède les vues et l'export sur téléphone. La barre mobile garde quatre destinations fréquentes ; toutes les sections restent dans le menu.
4. **Statut du scénario visible.** Le programme est fictif et les changements de matériel et d'incidents restent dans le navigateur. Les pages ne doivent pas laisser croire à une synchronisation ou à une production en direct.
5. **Entrée dans l'application.** La fiche complète du scénario reste sur l'écran de connexion ordinateur ; sur téléphone, un rappel court précède directement le formulaire. L'inscription crée seulement les accès : e-mail et mot de passe sont transmis à l'API ; la confirmation est vérifiée localement. Le prénom, le nom, le téléphone et le rôle ne sont plus demandés, car le parcours actuel ne les transmet pas à l'API. Les exigences du mot de passe sont affichées en texte, sans jauge fondée sur la couleur seule.

## Vérifications et limites

- Validation technique de la branche de la PR #9 avec Node 24 : architecture, 79 tests, lint, typage et compilation réussis. Les tests vérifient l'ordre des incidents, les règles d'inscription et les contrastes des couleurs de texte et de bordure.
- Inspection dans le navigateur sur ordinateur : ordre des urgences, état du parc, formulaires d'incident et de matériel, messages d'erreur, focus du premier champ à corriger et retour du focus après fermeture.
- Inspection des pages accueil, incidents et matériel à 320 px et 427 px : pas de défilement horizontal de la page ; contrôle visuel des cartes, filtres, actions et modales. Le parcours fiche matériel → incident déjà lié ouvre le bon suivi à 320 px.
- Inspection de la connexion et de l'inscription à 320 px : champs de connexion visibles dès le premier écran, libellés accessibles, erreurs associées et focus sur le premier champ à corriger. L'inscription sur un écran a été vérifiée sans créer de compte.
- Contrôle complémentaire à 390 px : la fiche d'incident affiche « 11 février 2026 à 11:00 », le lien matériel reste entier, la page ne déborde pas horizontalement et l'ouverture de la fiche matérielle liée fonctionne. Validation technique relancée après cette correction : 79 tests, lint, types et build réussis. Ce contrôle ne remplace pas le zoom réel à 200 %.
- Règle produit : commandes principales et champs d'au moins 44 px de haut ; bordures des contrôles à 3,03:1 sur leur fond clair. Les modales rendent le focus au déclencheur, ou au contenu principal si une navigation a retiré ce déclencheur. Les états gardent un libellé. La matrice des principaux couples texte/fond calculés va de 4,51:1 à 16,32:1. Ces mesures ne valent pas audit complet de conformité.
- À faire avant de déclarer la refonte relue : essai avec un véritable zoom navigateur à 200 %, essai avec lecteur d'écran et tests de compréhension auprès de personnes extérieures, idéalement des professionnels du spectacle. Le contrôle à 320 px vérifie le reflow à une largeur CSS étroite, mais ne remplace pas l'essai de zoom lui-même. Consigner les observations réelles dans #41 puis créer des tickets précis pour les difficultés constatées.

La [référence WCAG 2.2 du W3C](https://www.w3.org/TR/WCAG22/) guide les contrôles d'accessibilité. La PR est en relecture ; les essais au zoom réel et au lecteur d'écran restent explicitement demandés avant fusion. Les tickets #39, #40 et #42 restent ouverts et au statut « In review » jusqu'à l'intégration et la validation ; #41 reste « Ready » pour les tests externes.
