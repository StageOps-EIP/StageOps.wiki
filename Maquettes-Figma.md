# Maquettes Figma — site vitrine et produit

Cette page explique de A à Z les deux fichiers Figma de StageOps : ce qu'ils contiennent, comment ils sont organisés, d'où viennent les données affichées, comment les modifier sans casser le système, et ce qui diffère encore du code.

> **En bref.** Deux fichiers : le **site vitrine** (landing page) et le **produit** (application web de régie + application mobile terrain). Tous deux suivent la [direction artistique Rideau Rubis](https://github.com/StageOps-EIP/StageOps/wiki/Direction-artistique) et sont construits avec des styles, des composants et des instances, pas avec des formes isolées.

## Sommaire

1. [Accès aux fichiers](#1-accès-aux-fichiers)
2. [Organisation générale](#2-organisation-générale)
3. [Fichier « Site vitrine »](#3-fichier--site-vitrine-)
4. [Fichier « Produit » : design system](#4-fichier--produit--design-system)
5. [Fichier « Produit » : écrans web](#5-fichier--produit--écrans-web)
6. [Fichier « Produit » : application mobile terrain](#6-fichier--produit--application-mobile-terrain)
7. [Parcours utilisateurs et roadmap](#7-parcours-utilisateurs-et-roadmap)
8. [Iconographie métier](#8-iconographie-métier)
9. [Données affichées dans les maquettes](#9-données-affichées-dans-les-maquettes)
10. [Écarts connus avec le code](#10-écarts-connus-avec-le-code)
11. [Règles pour modifier les maquettes](#11-règles-pour-modifier-les-maquettes)
12. [Limites de l'outil et historique](#12-limites-de-loutil-et-historique)

---

## 1. Accès aux fichiers

| Fichier | Lien | Contenu |
| --- | --- | --- |
| **Site vitrine** | [StageOps — Site vitrine](https://www.figma.com/design/AoffRcZ0p8zDb9rmdZ48AI) | Landing page desktop 1440 px et mobile 390 px, design system de la vitrine |
| **Produit** | [StageOps — Produit (Web + Mobile)](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT) | 12 écrans web, 7 écrans mobile, design system, iconographie, parcours, roadmap |

Les fichiers sont hébergés dans l'espace Figma de Mathieu Simon (plan Starter). Pour les modifier, demander une invitation via le bouton **Share** du fichier. En lecture seule, le lien suffit une fois le fichier partagé.

## 2. Organisation générale

Le plan Starter de Figma limite chaque fichier à **3 pages**. Les contenus ont donc été regroupés :

| Fichier | Page 1 | Page 2 | Page 3 |
| --- | --- | --- | --- |
| Site vitrine | Couverture, design system, composants | Desktop — 1440 | Mobile — 390 |
| Produit | 🎨 Couverture, design system & roadmap | 🖥 Web — écrans | 📱 Mobile — app terrain |

Principes communs aux deux fichiers :

- **Styles de couleur et de texte** préfixés par fichier (`Vitrine/…` et `Produit/…`). Toute couleur ou typographie d'un écran est reliée à un style : changer le style met à jour tous les écrans.
- **Composants « masters »** regroupés dans un cadre `🧩 Composants (masters)` sur la première page. Les écrans n'utilisent que des **instances** de ces composants.
- **Auto-layout partout** : les cadres s'adaptent au contenu. Pour changer un texte, on l'édite et la mise en page suit.
- **Polices** : Fraunces (titres éditoriaux et logotype), DM Sans (interface), JetBrains Mono (codes, minutages). Si une police manque sur un poste, Figma la signale ; il faut l'installer depuis Google Fonts.

## 3. Fichier « Site vitrine »

![Aperçu du site vitrine, desktop et mobile](https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/vitrine-apercu.png)

### Sections de la landing page

La page reprend, dans l'ordre, le récit de [stageops-kappa.vercel.app](https://stageops-kappa.vercel.app) :

| # | Section | Message |
| --- | --- | --- |
| 1 | En-tête et hero | « Tout se joue *en coulisses*. » avec la scène illustrée et la carte d'incident « Le moteur tangue » |
| 2 | Constat | « Le spectacle est collectif. *La technique aussi.* » |
| 3 | Trois piliers | Un projet, le même diapason · Votre matériel, tous les repères · Un imprévu, le fil est gardé |
| 4 | Aperçu produit | « Voir. Comprendre. *Agir.* » avec une capture stylisée du tableau de bord |
| 5 | Les métiers | « Un outil qui connaît *votre côté du rideau.* » (onglets par métier et plateau) |
| 6 | Hors ligne | « Le réseau hésite. *Le spectacle continue.* » |
| 7 | Méthode | « Le bon geste. *Au bon moment.* » en trois étapes |
| 8 | FAQ | « Avant le *lever de rideau.* » |
| 9 | Appel à l'action | « Et si on préparait *la suite, ensemble* ? » |
| 10 | Pied de page | Logo, signature, liens |

Chaque section existe en **desktop (1440 px)** et en **mobile (390 px)** sur deux pages distinctes.

### Design system de la vitrine

- **Palette** (styles `Vitrine/…`) : fond `#F4EEE3`, papier `#FCF9F3`, velours `#4A0D1A`, pourpre `#8E1B2E`, nuit `#22100F`, or `#C9A14A`, ivoire `#FBF5EA`, lumière `#FFE3A1`, rubis `#D7263D`, encre `#16100F`.
- **12 styles de texte** : `Display/H1` à `H4`, `Text/Lead`, `Body`, `Small`, `Caption`, `Label/Eyebrow`, `Button`, `Nav`, `Mono`.
- **16 composants** : boutons (`Primary`, `Gold`, `Outline`, `Outline Light`, `Eye Link`), liens fléchés (clair et sombre), surtitres (`Eyebrow`), étiquettes (`Tag/Pill`, `Tag/Status`), `Nav/Link`, `FAQ/Item`, `Check/Item`, logos horizontaux clair et sombre.

## 4. Fichier « Produit » : design system

![Design system du produit](https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/produit-design-system.png)

Le cadre [Design system — Produit](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=3-2) documente deux thèmes qui partagent la même identité :

| Thème | Usage | Couleurs principales |
| --- | --- | --- |
| **Web clair « Rideau »** | Poste de régie, bureau | fond `#F8F4F0`, panneau `#FFFDFB`, velours `#3D0D17`, pourpre `#CB2942`, or `#E7A93A`, alerte `#B4233C` |
| **Mobile sombre** | Plateau, coulisses, faible lumière | velours `#3D0A14`, carte `#4E1420`, nuit `#120306`, rubis `#D7263D`, or `#F2B134`, ivoire `#FBF5EA`, alerte `#FF5A6A` |

Le thème web reprend les couleurs du code de l'application web (refonte Rideau, PR #7). Le thème mobile est sombre parce que l'application est utilisée en coulisses, où un écran clair éblouit et se voit depuis la salle.

**19 styles de texte** : `Web/Page title`, `Web/Production`, `Web/H2`, `Web/H3`, `Web/Body`, `Web/Body strong`, `Web/Small`, `Web/Caption`, `Web/Label`, `Web/Overline`, `Web/Number`, `Brand/Wordmark`, et côté mobile `Mobile/Title`, `H2`, `Body`, `Small`, `Label`, `Number`, `Overline`.

**38 composants**, rangés dans `🧩 Composants (masters)` :

| Famille | Composants |
| --- | --- |
| Boutons web | `Web/Button/Primary`, `Secondary`, `Ghost`, `Report` (« Signaler un incident ») |
| États du matériel | `Web/Badge/Opérationnel`, `À vérifier`, `Hors service`, `En réparation` |
| Priorités d'incident | `Web/Priorité/Faible`, `Moyenne`, `Élevée`, `Critique` |
| Statuts d'incident | `Web/Statut incident/Ouvert`, `En cours`, `Résolu`, `Fermé` |
| Formulaires | `Web/Input/Text`, `Select`, `Search`, `Web/Filter` |
| Navigation | `Web/Nav/Item`, `Nav/Item active`, `Web/Tab`, `Tab active` |
| Divers web | `Web/Avatar`, `Web/Toast/Succès`, `Web/Data notice` (« Données locales ») |
| Mobile | `Mobile/Button/Primary`, `Secondary`, 4 badges d'état, `Mobile/Chip` et `Chip active`, `Mobile/Sync banner/En ligne` et `Hors ligne`, `Mobile/Tab item` |

Les textes des instances se changent par leur calque `label`, `value`, `count` ou `sub`.

## 5. Fichier « Produit » : écrans web

![Aperçu des écrans web et mobile du produit](https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/produit-apercu.png)

*Aperçu de contrôle des écrans au 26/11/2026, avant le passage aux icônes métier du 30/11 (voir [section 8](#8-iconographie-métier)).*

Tous les écrans web sont en **1440 × 1024**, avec la barre latérale, l'en-tête commun (fil d'Ariane, « Données locales », notifications, **+ Signaler un incident**) et la zone de contenu.

| Écran | Lien | Ce qu'il montre |
| --- | --- | --- |
| Connexion | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=4-147) | Entrée en régie, production active « Hamlet » |
| Vue générale | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=4-199) | Production en régie, préparation 78 %, « À traiter maintenant », programme, matériel, aperçu du plateau |
| Parc matériel | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=4-456) | Compteurs par état, recherche, filtres, tableau des 8 équipements, export CSV |
| Fiche équipement (modale) | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=4-766) | Projecteur Robe BMFL hors service, incident lié, changement d'état |
| Incidents | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=5-345) | Onglets par statut, cartes priorisées, panneau de détail et résolution |
| Nouvel incident (modale) | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=5-645) | Titre, description, priorité, équipement lié (passe à « À vérifier ») |
| Conducteur et planning | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=5-1007) | Semaine, détail de l'évènement, checklist, matériel et équipe |
| Équipe et droits | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=5-1207) | Membres, rôles, permissions par pôle |
| Paramètres | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=6-641) | Lieu, salle, langue, fuseau, convention Cour/Jardin |
| Éditeur du plateau 3D | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=6-779) | Mode Décor / Conduite, arborescence de scène, propriétés de la lumière, timeline des cues |
| États vides, alertes et toasts | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=6-1069) | Listes vides, confirmations, alerte de stockage plein |
| Responsive 390 | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=6-1135) | Vue générale sur téléphone avec barre d'onglets |

Le rendu du plateau dans l'éditeur est une **illustration vectorielle** du canvas Three.js (rideaux, faisceaux, praticable, personnage, gizmo de déplacement). Ce n'est pas une capture du moteur 3D.

## 6. Fichier « Produit » : application mobile terrain

Les 7 écrans mobiles sont en **390 × 844** (iPhone standard), thème sombre, barre d'onglets en bas : Tableau de bord, Inventaire, Incident, Sync, Réglages.

| Écran | Lien | Ce qu'il montre |
| --- | --- | --- |
| Tableau de bord | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=7-147) | Bandeau de synchro, 4 compteurs, Scanner QR / Créer incident, incidents récents |
| Inventaire | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=7-253) | Recherche, filtres par catégorie et par état, liste du matériel |
| Scanner QR | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=7-384) | Viseur, équipement détecté (QR-LIGHT-008) |
| Fiche équipement | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=7-428) | Identité, QR, localisation, responsable, notes, changer le statut, signaler |
| Déclarer un incident | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=7-498) | Mode hors ligne, titre, description, sévérité, équipement concerné |
| File de synchronisation | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=7-567) | Évènements en attente, échoués, envoyés ; Réessayer / Remettre en attente |
| Réglages | [ouvrir](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=7-668) | Version, API, mode offline-first, base locale, production, lieu, rôle |

Ces écrans suivent les fonctionnalités décrites dans le README de [StageOps-mobile-app](https://github.com/StageOps-EIP/StageOps-mobile-app) : tableau de bord, inventaire, incidents, synchronisation.

## 7. Parcours utilisateurs et roadmap

Sur la première page du fichier produit :

- **[Parcours utilisateurs](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=3-577)** : trois parcours clés, écran par écran :
  1. signaler un incident lié au matériel (web) ;
  2. déclarer un incident sur le terrain, hors connexion, puis le synchroniser (mobile) ;
  3. préparer une conduite 3D (web).
- **[Roadmap — GitHub Project](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=3-732)** : les jalons du projet, le workflow des tickets et les champs du GitHub Project, reconstitués à partir de [METHODOLOGIE_PROJET.md](https://github.com/StageOps-EIP/StageOps/blob/main/METHODOLOGIE_PROJET.md) et de ce wiki.

## 8. Iconographie métier

![Planche d'iconographie dans Figma](https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/iconographie-figma.png)

Depuis le 30/11/2026, le fichier produit contient une planche **[Iconographie — Produit](https://www.figma.com/design/DkS4dRG3Qva5q9UlK0FLnT?node-id=16-147)** avec **27 icônes dessinées pour StageOps**.

### Règles de dessin

- **Grille 24 px**, trait de **1,6 px**, extrémités et angles arrondis.
- **Duotone** : contour plein + aplat de la même couleur à **20 %** d'opacité. Une seule couleur par icône, donc elle s'adapte à tous les fonds.
- **Un objet réel de la régie** plutôt qu'une métaphore générique : un projecteur suspendu à sa perche plutôt qu'une ampoule, un flight case plutôt qu'un carton, des faders plutôt que des curseurs abstraits.
- **Couleur selon le contexte** : velours `#3D0D17` sur fond clair, pourpre `#CB2942` pour une action, or `#F2B134` ou ivoire `#FBF5EA` sur l'app mobile, `#FF5A6A` pour une alerte.
- Les icônes d'interface pure (chevrons, recherche, croix, horloge, utilisateur, mail, téléphone) restent volontairement simples.

### Catalogue

| Icône | Nom | Rôle | Famille |
| :---: | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/projecteur.svg" width="32" alt="Projecteur (Lumière)"> | `projecteur` | Projecteur (Lumière) | Matériel scénique |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/lyre.svg" width="32" alt="Lyre asservie"> | `lyre` | Lyre asservie | Matériel scénique |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/enceinte.svg" width="32" alt="Enceinte (Son)"> | `enceinte` | Enceinte (Son) | Matériel scénique |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/micro.svg" width="32" alt="Micro HF"> | `micro` | Micro HF | Matériel scénique |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/console.svg" width="32" alt="Console de mixage"> | `console` | Console de mixage | Matériel scénique |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/ecranLed.svg" width="32" alt="Écran LED (Vidéo)"> | `ecranLed` | Écran LED (Vidéo) | Matériel scénique |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/videoprojecteur.svg" width="32" alt="Vidéoprojecteur"> | `videoprojecteur` | Vidéoprojecteur | Matériel scénique |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/praticable.svg" width="32" alt="Praticable (Plateau)"> | `praticable` | Praticable (Plateau) | Matériel scénique |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/casque.svg" width="32" alt="Sécurité (EPI)"> | `casque` | Sécurité (EPI) | Matériel scénique |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/accroche.svg" width="32" alt="Accroche / levage"> | `accroche` | Accroche / levage | Matériel scénique |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/xlr.svg" width="32" alt="Câble DMX / XLR"> | `xlr` | Câble DMX / XLR | Matériel scénique |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/flightcase.svg" width="32" alt="Flight case (Parc)"> | `flightcase` | Flight case (Parc) | Matériel scénique |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/dashboard.svg" width="32" alt="Vue générale"> | `dashboard` | Vue générale | Navigation produit |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/scene3d.svg" width="32" alt="Plateau 3D"> | `scene3d` | Plateau 3D | Navigation produit |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/conducteur.svg" width="32" alt="Conducteur (cues)"> | `conducteur` | Conducteur (cues) | Navigation produit |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/incident.svg" width="32" alt="Incident"> | `incident` | Incident | Navigation produit |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/equipe.svg" width="32" alt="Équipe (intercom)"> | `equipe` | Équipe (intercom) | Navigation produit |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/faders.svg" width="32" alt="Paramètres (faders)"> | `faders` | Paramètres (faders) | Navigation produit |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/operationnel.svg" width="32" alt="Opérationnel"> | `operationnel` | Opérationnel | États et actions |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/aVerifier.svg" width="32" alt="À vérifier"> | `aVerifier` | À vérifier | États et actions |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/horsService.svg" width="32" alt="Hors service"> | `horsService` | Hors service | États et actions |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/reparation.svg" width="32" alt="En réparation"> | `reparation` | En réparation | États et actions |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/scan.svg" width="32" alt="Scanner QR"> | `scan` | Scanner QR | États et actions |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/sync.svg" width="32" alt="Synchronisation"> | `sync` | Synchronisation | États et actions |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/horsLigne.svg" width="32" alt="Hors ligne"> | `horsLigne` | Hors ligne | États et actions |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/go.svg" width="32" alt="GO / lancer le cue"> | `go` | GO / lancer le cue | États et actions |
| <img src="https://raw.githubusercontent.com/StageOps-EIP/StageOps/main/docs/wiki/maquettes-figma/icones/notification.svg" width="32" alt="Notification"> | `notification` | Notification | États et actions |

Composants Figma : `Icon/Matériel/…`, `Icon/Navigation/…`, `Icon/États/…`. Dans les écrans, chaque icône est une instance nommée `icon/<nom>` (par exemple `icon/projecteur`).

### Ce qui a été remplacé dans les écrans

118 icônes génériques ont été remplacées dans les écrans web, mobile et dans les composants de base. Chaque icône a gardé sa taille, sa position et sa couleur.

| Ancienne icône | Nouvelle icône | Remplacements |
| --- | --- | --- |
| Boîte (parc matériel, inventaire) | Flight case | 21 |
| Boîte (machinerie, objets de scène) | Praticable | 9 |
| Ampoule | Projecteur | 18 |
| Triangle d'alerte | Incident | 16 |
| Cloche | Notification | 10 |
| Maison | Vue générale (jauge) | 7 |
| Synchro | Synchronisation (nuage) | 7 |
| Haut-parleur | Enceinte | 6 |
| Curseurs | Paramètres (faders) | 6 |
| Calques | Plateau 3D | 5 |
| Film | Écran LED | 3 |
| QR code | Scanner QR | 3 |
| Bouclier | Sécurité (casque) | 2 |
| Wi-Fi barré | Hors ligne | 2 |
| Lecture | GO / lancer le cue | 1 |
| Groupe | Équipe (intercom) | 1 |
| Calendrier | Conducteur | 1 |

Les fichiers SVG du catalogue sont dans le dépôt principal, dossier [`docs/wiki/maquettes-figma/icones/`](https://github.com/StageOps-EIP/StageOps/tree/main/docs/wiki/maquettes-figma/icones). Ils sont en velours pour l'affichage ; pour les intégrer dans le code web ou mobile, remplacer `#3D0D17` par `currentColor` afin que l'icône prenne la couleur du texte.

## 9. Données affichées dans les maquettes

Les maquettes réutilisent les **données de démonstration de l'application web** pour que les écrans soient cohérents entre eux et avec le code :

- **Production** : « Hamlet », Théâtre National, Grande Salle, représentation 20:00–23:00.
- **8 équipements** : console son DiGiCo SD12, projecteur Robe BMFL (hors service), écran LED 4×3 m, enceinte L-Acoustics K2, machinerie cinétique (en réparation), console lumière GrandMA3, harnais de sécurité, projecteur Fresnel 2 kW.
- **8 incidents**, dont la fuite hydraulique du praticable mobile (critique) et la panne du BMFL (élevée).
- **5 membres d'équipe** : Marie Lambert (son), Thomas Dubois (lumière), Sophie Martin (vidéo), Jean Moreau (plateau), Claire Rousseau (sécurité).

Comme dans l'application, ces données sont datées de **février 2026**.

## 10. Écarts connus avec le code

| Sujet | Maquette | Code actuel | À décider |
| --- | --- | --- | --- |
| Couleur « Opérationnel » | Or | Vert (`--status-success: #376f5c`) | Garder l'or (cohérent avec Rideau) ou repasser au vert (convention universelle) |
| Icônes | 27 icônes métier | Icônes génériques (Ionicons côté mobile) | Intégrer le pack SVG dans le web et le mobile |
| Thème de l'app mobile | Sombre Rideau (velours, or, ivoire) | Palette ardoise et bleu ciel du prototype (`#0f172a`, `#38bdf8`) | Appliquer le thème Rideau au mobile |
| Scanner QR (mobile) | Écran complet avec viseur | Bouton présent, pas de lecture caméra | Ajouter la lecture QR |
| Réglages (mobile) | Écran complet | Écran provisoire | Implémenter |
| Inscription (web) | Non maquettée | Page `/register` existante | Maquetter si besoin |
| Hero du site vitrine | Illustration vectorielle de la scène | Photo | Remplacer par la photo dans Figma si on veut une maquette identique |
| Roadmap | Statuts en partie déduits ; jalon 1 marqué « Statut à confirmer » | GitHub Project | Mettre à jour le cadre depuis le GitHub Project |

## 11. Règles pour modifier les maquettes

1. **Ne jamais détacher une instance** (`Detach instance`) : modifier le composant master dans `🧩 Composants (masters)`, tous les écrans suivent.
2. **Utiliser les styles** existants (`Produit/…`, `Vitrine/…`) au lieu d'une couleur ou d'une taille tapée à la main. Si une couleur manque, l'ajouter au design system et à la page [Direction artistique](https://github.com/StageOps-EIP/StageOps/wiki/Direction-artistique).
3. **Garder l'auto-layout** : pour déplacer un élément, changer son ordre dans le calque parent plutôt que de le sortir du flux.
4. **Icônes** : insérer une instance de `Icon/…`, la mettre à la taille voulue (16, 18, 20, 24 px…) et recolorer ses calques avec la couleur du contexte. Une nouvelle icône suit les règles de la section 8 et rejoint la planche d'iconographie.
5. **Données** : rester sur le jeu de démonstration (section 9) pour que les écrans racontent la même histoire.
6. **Nommer les cadres** comme les écrans existants (`Web — …`, `Mobile — …`) et noter tout écart avec le code dans la section 10.

## 12. Limites de l'outil et historique

### Limites du plan Starter

- **3 pages maximum par fichier**, d'où les pages regroupées (section 2).
- **Plugins de développement** : on ne peut les importer que depuis l'application **Figma desktop**, pas depuis le navigateur (menu Plugins → Development → Import plugin from manifest).

### Historique

| Date | Évolution |
| --- | --- |
| Avant le 26/11/2026 | Maquette « StageOps UI Design » (Figma Make), à l'origine du code d'interface web, et fichier de direction artistique `StageOps_DA_Rideau_Figma.svg` conservé dans le dépôt web |
| 26/11/2026 | Création des deux fichiers : site vitrine (desktop, mobile, design system) et produit (design system, 12 écrans web, 7 écrans mobile, parcours, roadmap) |
| 26/11/2026 | Correction de la timeline de l'éditeur 3D, qui était coupée en bas de l'écran |
| 30/11/2026 | Ajout de l'iconographie métier (27 icônes) et remplacement de 118 icônes dans les écrans |

### Voir aussi

- [Direction artistique — Rideau Rubis](https://github.com/StageOps-EIP/StageOps/wiki/Direction-artistique)
- [Feature Web - Refonte Rideau](https://github.com/StageOps-EIP/StageOps/wiki/Feature-Web---Refonte-Rideau)
- [Décisions UX et accessibilité Web](https://github.com/StageOps-EIP/StageOps/wiki/Decisions-UX-et-accessibilite-Web)
- [Architecture Web](https://github.com/StageOps-EIP/StageOps/wiki/Architecture-Web)
