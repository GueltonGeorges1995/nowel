# 01: Une Partie jouable à la place du menu

**What to build:** en ouvrant la page, le Joueur trouve « Morpion de Noël » à la place du menu, dans le même décor, et peut jouer une Partie complète contre un Ordinateur qui joue au hasard, puis rejouer. Règles et mise en page : voir la spec (`../spec.md`).

**Blocked by:** None (can start immediately).

**Status:** resolved

- [x] Avant toute modification, le tag local `menu-noel-2026` pointe sur `1a43ab9`. Il n'est pas poussé.
- [x] Plats, illustrations des plats et styles devenus inutiles sont retirés ; la spec du menu et la branche du prototype restent en place.
- [x] Le décor du menu est conservé : palette, fond étoilé, double cadre doré, typographie, bandes latérales, coins de houx, neige, agrandissement sur très grand écran.
- [x] Titre, onglet, description et aperçu de partage parlent du jeu et non plus du menu.
- [x] Le Joueur pose un Sucre d'orge dans une case vide ; l'Ordinateur répond par une Boule après environ une demi-seconde.
- [x] Une case occupée, un clic pendant le tour de l'Ordinateur ou après la fin de la Partie ne font rien.
- [x] « Gagné ! », « Perdu ! » ou « Égalité ! » s'affiche à la fin ; un alignement sur la neuvième case est une victoire, pas une égalité.
- [x] « Rejouer » apparaît en fin de Partie sans faire bouger le plateau. Le Joueur commence la première Partie, puis on alterne à chaque Partie terminée.
- [x] La Partie se joue entièrement au clavier : focus visible, cases libellées (position et contenu), message annoncé aux lecteurs d'écran.
- [x] Pas de défilement horizontal à 375, 768, 1280 et 3440 px de large ; les cases sont faciles à toucher sur téléphone.
- [x] Sans neige ni animation des cases avec `prefers-reduced-motion`.
- [x] Rien n'est poussé sur `main`.

## Comments

2026-12-26 : fait dans `index.html`, commité en local, rien de poussé. Vérifié dans Chrome headless par un script jetable (Parties, clavier, largeurs, `prefers-reduced-motion`). Non vérifié : un vrai téléphone et un vrai lecteur d'écran. En plus du ticket, chaque coup de l'Ordinateur est annoncé aux lecteurs d'écran (user story 9).
