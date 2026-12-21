# Spec : Page web du menu de Noël

Status: resolved

**État au 21/12/2026 : construite et publiée.** La page vit dans `index.html` (fichier unique, à la racine) et est en ligne sur https://gueltongeorges1995.github.io/nowel/ (GitHub Pages, publiée depuis `main`, dépôt `GueltonGeorges1995/nowel`). Toute modification du menu = éditer `index.html`, commiter, pousser sur `main` ; le site se met à jour en ~1 min. Cette spec reste la référence des décisions ; les changements demandés après publication sont consignés dans « Further Notes ».

## Problem Statement

Pour les repas de Noël (réveillon du 24 et repas du 25 décembre), je veux partager le menu avec ma famille de façon simple et agréable. Aujourd'hui, le menu n'existe que sous forme de texte brut : il ne donne pas envie, ne dit pas ce que contient chaque plat, et se perd facilement dans une conversation. Le but est que chacun puisse savoir et se souvenir de ce qu'on va manger, depuis n'importe quel appareil.

## Solution

Une petite page web publique, accessible par un simple lien (`https://gueltongeorges1995.github.io/nowel/`), qui présente le menu des deux repas. Chaque élément du menu a sa propre carte avec une illustration dessinée et une courte description appétissante. La page a une ambiance festive de Noël (rouge, vert sapin, doré, légère neige qui tombe), fonctionne sur téléphone, tablette et ordinateur, et se consulte uniquement en lecture.

## User Stories

1. En tant que membre de la famille, je veux ouvrir la page depuis un lien reçu par message, afin de consulter le menu sans rien installer.
2. En tant que membre de la famille, je veux voir le titre « Menu de Noël » en haut de la page, afin de comprendre immédiatement de quoi il s'agit.
3. En tant que membre de la famille, je veux voir le menu du 24 décembre puis celui du 25 décembre, afin de distinguer les deux repas.
4. En tant que membre de la famille, je veux un petit menu de navigation en haut de page, afin d'aller directement au 24 ou au 25 sans défiler.
5. En tant que membre de la famille, je veux que chaque repas soit découpé en sections (Apéritif, Plat, Dessert ; Entrée, Plat, Dessert), afin de suivre l'ordre du repas.
6. En tant que membre de la famille, je veux une carte séparée pour chaque feuilleté (saucisse-moutarde, jambon-emmental) et pour la verrine mousse de chorizo et fromage frais, afin de savoir exactement ce qu'il y aura.
7. En tant que membre de la famille, je veux une carte séparée pour chaque toast (salade d'œuf, pâté à la crème, truite fumée), afin de connaître chaque garniture.
8. En tant que membre de la famille, je veux voir les graines, le fromage en dés et les bâtonnets de carotte sauce fromage frais à l'ail comme cartes distinctes, afin d'avoir le détail complet de l'apéritif.
9. En tant que membre de la famille, je veux voir les croquettes de crevettes et les Saint-Jacques comme deux cartes, afin de connaître le plat du réveillon.
10. En tant que membre de la famille, je veux voir les bûches et le gâteau noix-chocolat avec glace vanille comme cartes de dessert, afin de savoir ce qui nous attend en fin de repas.
11. En tant que membre de la famille, je veux voir une carte unique « Restes de l'apéritif » en entrée du 25, afin de savoir que l'apéro de la veille revient sans tout répéter.
12. En tant que membre de la famille, je veux voir la dinde sauce champagne, les croquettes fraîches de pommes de terre, les pommes macaire et les pommes princesses comme cartes du plat du 25, afin de connaître le repas du jour de Noël.
13. En tant que membre de la famille, je veux voir les desserts du 25 affichés en cartes complètes (identiques à ceux du 24), afin d'avoir l'information complète même si le dessert n'est pas encore définitivement tranché.
14. En tant que membre de la famille, je veux que chaque carte affiche une illustration du plat, afin de visualiser ce que je vais manger.
15. En tant que membre de la famille, je veux que toutes les illustrations aient le même style, afin que la page soit harmonieuse.
16. En tant que membre de la famille, je veux une courte description (1 à 2 phrases) sous chaque plat, afin de savoir ce qu'il contient et avoir envie de le goûter.
17. En tant que membre de la famille sur téléphone, je veux que les cartes s'empilent lisiblement sur une colonne, afin de lire confortablement sans zoomer.
18. En tant que membre de la famille sur tablette, je veux que les cartes s'organisent sur plusieurs colonnes, afin de profiter de la largeur de l'écran.
19. En tant que membre de la famille sur ordinateur, je veux une mise en page en grille aérée, afin de voir plusieurs plats d'un coup d'œil.
20. En tant que membre de la famille, je veux une ambiance visuelle festive (rouge, vert sapin, doré), afin que la page rappelle les fêtes et fasse plaisir.
21. En tant que membre de la famille, je veux une légère neige animée en arrière-plan, afin de renforcer l'ambiance de Noël sans gêner la lecture.
22. En tant que personne sensible aux animations, je veux que la neige soit désactivée quand mon appareil demande de réduire les animations, afin de consulter la page confortablement.
23. En tant que membre de la famille, je veux que la page charge rapidement même avec une connexion mobile faible, afin de la consulter n'importe où.
24. En tant que membre de la famille, je veux que la page soit lisible (contrastes suffisants, tailles de texte confortables), afin que tout le monde, y compris les plus âgés, puisse la lire.
25. En tant qu'organisateur, je veux pouvoir modifier un plat ou une description facilement dans un seul fichier, afin de mettre à jour le menu si quelque chose change.
26. En tant qu'organisateur, je veux valider la page en local avant sa publication, afin de m'assurer qu'elle me plaît avant de la partager.
27. En tant qu'organisateur, je veux que la page soit publiée sur GitHub Pages, afin d'avoir une URL stable à partager gratuitement.
28. En tant qu'organisateur, je veux pouvoir remplacer plus tard une illustration par une photo libre de droits ou personnelle, afin d'ajuster un dessin qui ne me plaît pas.

## Implementation Decisions

- **Livrable unique** : un seul fichier HTML statique contenant le contenu, le CSS (vanilla, sans Tailwind ni framework) et les illustrations SVG en ligne. Pas d'étape de build, pas de dépendance JavaScript externe.
- **Hébergement** : dépôt GitHub public nommé `nowel` sur le compte `GueltonGeorges1995`, publié via GitHub Pages. URL cible : `https://gueltongeorges1995.github.io/nowel/`. Le push et l'activation de Pages se font via la CLI `gh`, uniquement après validation locale par l'organisateur.
- **Structure de page** : une seule page à défilement vertical. En-tête « Menu de Noël », navigation par ancres vers « 24 décembre » et « 25 décembre ». Aucune phrase d'accueil, aucun texte humoristique ajouté.
- **Contenu du menu** (source de vérité, fourni par l'organisateur) :
  - **Réveillon du 24 décembre**
    - Apéritif : Feuilleté saucisse-moutarde · Verrine mousse de chorizo et fromage frais (était un feuilleté, changé le 21/12) · Feuilleté jambon-emmental · Toast salade d'œuf · Toast pâté à la crème · Toast truite fumée · Graines · Fromage en dés · Bâtonnets de carotte, sauce fromage frais à l'ail
    - Plat : Croquettes de crevettes · Saint-Jacques
    - Dessert : Bûches · Gâteau noix-chocolat et glace vanille
  - **Repas du 25 décembre**
    - Entrée : Restes de l'apéritif (une seule carte, liste des éléments en texte)
    - Plat : Dinde sauce champagne · Croquettes fraîches de pommes de terre · Pommes macaire · Pommes princesses (le gratin dauphinois a été remplacé le 21/12)
    - Dessert : Bûches · Gâteau noix-chocolat et glace vanille (cartes complètes, identiques au 24)
- **Granularité** : une carte par élément du menu. 18 illustrations distinctes (9 apéritif, 2 plat du 24, 2 desserts, 1 restes, 4 plat du 25) ; les desserts du 25 réutilisent les illustrations du 24.
- **Illustrations** : SVG dessinés à la main, style flat uniforme, palette festive. Remplaçables au cas par cas par une photo libre de droits si un dessin ne convient pas.
- **Descriptions** : rédigées par l'agent, 1 à 2 phrases courtes et appétissantes par plat, en français.
- **Direction visuelle — validée par prototype : « Carte de restaurant »** (variante B, préférée à une grille de cartes et à une frise en zigzag) :
  - Fond bordeaux en dégradé radial (clair en haut, sombre en bas), couvrant toute la hauteur de l'écran, avec un semis d'étoiles dorées très discret en motif répété.
  - Le menu est une **colonne unique et étroite**, façon menu imprimé, dans un double cadre doré (bordure + contour décalé).
  - Typographie serif : titre « Menu de Noël » en italique doré ; titres des jours en petites capitales espacées, suivis d'un ornement « ❦ ✦ ❦ » ; noms de sections (Apéritif, Plat…) en italique centré.
  - Chaque plat est une **ligne** : illustration dans un **médaillon rond** crème cerclé d'or à gauche, nom en doré et description en dessous à droite, séparateur pointillé doré entre les plats. (Ce ne sont donc plus des « cartes » au sens grille ; « carte » dans cette spec désigne une ligne de plat.)
  - **Décorations de Noël sur les côtés** (grands écrans) : deux bandes verticales répétées (houx, boule dorée, étoile, sucre d'orge, flocon), **collées au menu** dans un bloc centré `[déco] [menu] [déco]` — jamais plaquées aux bords de l'écran. La bande de droite est en miroir et décalée.
  - **Petits écrans (≤ ~1000 px)** : les bandes disparaissent, remplacées par un brin de houx dans chacun des 4 coins du cadre.
  - **Très grands écrans (≥ ~1800 px, ex. 34" ultra-large)** : tout grandit (texte, largeur du menu, médaillons, décorations) pour rester lisible et harmonieux.
  - Illustrations SVG : style flat validé sur 5 plats (feuilleté, toast truite, Saint-Jacques, bûche, dinde).
  - Prototype complet (les 3 variantes + barre de bascule) conservé sur la branche git `prototype/menu-noel-style`, hors `main`.
- **Responsive** : mobile d'abord. Une seule colonne de menu sur tous les écrans (choix du prototype) ; ce sont les décorations et les tailles qui s'adaptent (coins de houx → bandes latérales → agrandissement sur très grand écran). Cibles vérifiées : téléphone, tablette, PC, écran 34" ultra-large (3440 px).
- **Animation** : neige légère et discrète en arrière-plan, en CSS (ou JS minimal), désactivée via `prefers-reduced-motion`.
- **Langue** : français uniquement.

## Testing Decisions

- **Un seul point de test, au plus haut niveau : la page rendue dans le navigateur.** On ne teste que ce que la famille verra, jamais les détails d'implémentation.
- **Pas de suite de tests automatisée** : une checklist manuelle déroulée par l'agent avant publication, jugée suffisante pour une page statique à usage ponctuel.
- **Checklist** :
  1. Chaque élément du menu ci-dessus est présent, dans la bonne section, avec son illustration et sa description.
  2. La page s'affiche correctement à ~375 px (téléphone), ~768 px (tablette), ~1280 px (ordinateur) et 3440 px (34" ultra-large), avec les décorations centrées autour du menu.
  3. La navigation mène bien aux sections du 24 et du 25.
  4. La neige est désactivée quand `prefers-reduced-motion` est actif.
  5. La page est servie correctement depuis l'URL GitHub Pages après publication.
- **Prior art** : aucune (dépôt vide).

## Out of Scope

- Toute interactivité : votes, commentaires, « qui apporte quoi », allergies, inscriptions.
- Interface d'administration ou édition du menu depuis le navigateur.
- Framework CSS/JS (Tailwind, React…) et étape de build.
- Nom de domaine personnalisé.
- Traduction dans une autre langue.
- Phrase d'accueil, message personnalisé ou ton humoristique.
- Photos personnelles de la famille (possible plus tard, au cas par cas).

## Further Notes

- Délai : le plus rapidement possible, idéalement partagé avant le réveillon du 24 décembre 2026.
- Le dessert n'est pas encore définitivement tranché pour le 25 : il est volontairement identique au 24 pour l'instant, et pourra être modifié dans le fichier unique.
- **Prototype (21/12/2026)** — Question : « à quoi doit ressembler la page ? ». Verdict : variante B « Carte de restaurant », avec décorations latérales centrées autour du menu (retour de l'organisateur : sur grand écran, des décorations aux bords de l'écran paraissaient bizarres ; la page sera aussi vue sur un 34"). Source : branche `prototype/menu-noel-style`, fichier `prototype-menu.html` (`?variant=A|B|C`).
- **Construction (21/12/2026)** : `index.html` construit dans le style B, 19 lignes de plats (24 : 9 apéritif + 2 plat + 2 desserts ; 25 : 1 entrée + 3 plat + 2 desserts), 17 illustrations SVG distinctes. Revue `/code-review` (Standards + Spec) faite ; corrections appliquées : texte agrandi sur très grand écran (`html { font-size: 115% }` ≥ 1800 px), neige derrière le menu, fond fixe sur `body::before` (compatible iPhone), largeur des bandes en variable `--side-w`. Décisions de l'organisateur lors de la revue : ingrédients inventés retirés des descriptions (ciboulette, aneth) ; nom « Toast à la truite fumée » conservé ; carte des restes en texte groupé conservée.
- **Ajustements après construction** : plus d'espace entre les sections (Apéritif / Plat / Dessert) et entre les deux jours.
- **Publication (21/12/2026)** : dépôt public `GueltonGeorges1995/nowel`, GitHub Pages depuis `main`. Le compte GitHub bloque les commits portant l'email personnel : le dépôt est configuré localement avec l'email noreply `49947507+GueltonGeorges1995@users.noreply.github.com`.
- **Changement de menu (21/12/2026)** : « Feuilleté mousse de chorizo et fromage frais » devient « Verrine mousse de chorizo et fromage frais », avec une nouvelle illustration (verre à couches) ; la carte des restes du 25 mentionne désormais les verrines.
- **Vérification non faite** : rendu à ~375 px (le navigateur sans affichage utilisé pour les captures, Edge, ne descend pas sous ~500 px). À contrôler sur un vrai téléphone.
- **Changement de menu (21/12/2026)** : le « Gratin dauphinois » du 25 est remplacé par deux plats, « Croquettes fraîches de pommes de terre » et « Pommes macaire », chacun avec sa propre illustration (cylindres panés ; galettes poêlées). Quantités indiquées par l'organisateur : 10 croquettes, 2 pommes macaire (non affichées sur la page).
