# Spec : Morpion de Noël

Status: resolved

Publié le 2026-12-26 (`4016464`) sur https://gueltongeorges1995.github.io/nowel/, après essai et accord de l'organisateur. Les 10 points de la checklist passent dans Chrome headless. Non vérifié : un vrai téléphone et un vrai lecteur d'écran. L'ancien menu reste au tag `menu-noel-2026`. Le vocabulaire (Partie, Pion, Niveau, Score…) est défini dans `GLOSSARY.md`.

## Problem Statement

Noël est passé : la page « Menu de Noël » ne sert plus. Je veux la remplacer par un petit jeu, en gardant la même ambiance et le même lien.

## Solution

Un morpion classique en 3×3, seul contre l'Ordinateur, à la place du menu sur https://gueltongeorges1995.github.io/nowel/. Il reprend la direction artistique « carte de restaurant » du menu.

## User Stories

1. En tant que Joueur, je veux ouvrir le jeu depuis le lien du menu et jouer tout de suite, sans rien installer ni régler.
2. En tant que Joueur, je veux poser un Sucre d'orge en touchant une case vide.
3. En tant que Joueur, je veux voir l'Ordinateur poser sa Boule après un court instant, afin de suivre son coup.
4. En tant que Joueur, je veux choisir entre Facile, Moyen et Imbattable, afin que petits et grands s'amusent.
5. En tant que Joueur, je veux voir clairement si j'ai gagné, perdu ou fait égalité, et avec quels Pions.
6. En tant que Joueur, je veux rejouer d'un seul geste.
7. En tant que Joueur, je veux voir mon Score au Niveau affiché.
8. En tant que Joueur sur téléphone, je veux que le plateau tienne dans la largeur de l'écran, avec des cases faciles à toucher.
9. En tant que Joueur au clavier ou avec un lecteur d'écran, je veux pouvoir jouer une Partie entière.
10. En tant que personne sensible aux animations, je veux que la neige et les effets soient désactivés quand mon appareil le demande.
11. En tant qu'organisateur, je veux valider le jeu en local avant sa publication.
12. En tant qu'organisateur, je veux pouvoir retrouver la page du menu.

## Implementation Decisions

### Règles

- Morpion classique : trois Pions alignés (ligne, colonne ou diagonale) gagnent ; plateau plein sans alignement, égalité.
- Le Joueur a toujours les Sucres d'orge, l'Ordinateur toujours la Boule.
- Le Joueur commence la première Partie. Ensuite, on alterne à chaque Partie terminée, quel que soit le résultat.
- L'Ordinateur joue après environ une demi-seconde. Pendant ce temps, le plateau n'accepte aucun coup.

### Niveaux

- Trois Niveaux, avec **Moyen** par défaut :
  - **Facile** : une case vide au hasard.
  - **Moyen** : gagne s'il le peut, bloque 3 fois sur 4 quand le Joueur menace de gagner, sinon joue au hasard. *(Réglage proposé par l'agent, à ajuster après essai.)*
  - **Imbattable** : joue parfaitement (minimax) et ne perd jamais.
- Changer de Niveau abandonne la Partie en cours, remet le Score à zéro et lance une nouvelle Partie où le Joueur commence. Un coup de l'Ordinateur encore en attente est annulé.

### Score

- Victoires, égalités et défaites du Joueur, au Niveau affiché.
- Gardé en mémoire dans la page seulement : il repart à zéro quand on la ferme ou la recharge.

### Fin de Partie

- Message sous le plateau : « Gagné ! », « Perdu ! » ou « Égalité ! ».
- Les trois cases gagnantes s'illuminent en doré, avec un halo sur la case et pas seulement une couleur de Pion, puisque la Boule est déjà dorée.
- Si le Joueur gagne, la neige tombe plus fort pendant quelques secondes.
- Le bouton « Rejouer » apparaît à la fin de la Partie. Aucun son.

### Page

- Titre : « Morpion de Noël » (page, onglet et aperçu de partage).
- De haut en bas dans le cadre : titre, ornement « ❦ ✦ ❦ », choix du Niveau, plateau, message, « Rejouer », Score.
- L'emplacement du message et du bouton est réservé, pour que le plateau ne bouge pas en fin de Partie.
- **Repris du menu sans changement** : palette bordeaux, or et crème, fond étoilé, double cadre doré, typographie serif, bandes de décorations latérales, coins de houx sur petit écran, neige, agrandissement sur très grand écran.
- **Nouveau** : cases crème cerclées d'or, dans l'esprit des médaillons ; Sucre d'orge et Boule en SVG, dessinés d'après les motifs des bandes latérales. Les deux Pions se distinguent par leur forme, pas seulement par leur couleur.
- Accessibilité : chaque case est un vrai bouton, avec un libellé (position et contenu) et un focus visible ; le message est annoncé aux lecteurs d'écran.
- `prefers-reduced-motion` : ni neige, ni neige renforcée, ni animation des cases.
- Un seul fichier `index.html`, en HTML, CSS et JavaScript sans dépendance ni build. En français uniquement.

### Retrait du menu

- Tag git `menu-noel-2026` posé sur le dernier commit du menu (`1a43ab9`) avant toute modification.
- Les plats, leurs illustrations et leurs styles sont retirés de `index.html`.
- `.scratch/menu-noel/spec.md` et la branche `prototype/menu-noel-style` restent en place.
- Même dépôt et même adresse. Le push sur `main`, qui remplace le menu en ligne, et celui du tag se font seulement après validation locale par l'organisateur.

## Testing Decisions

Comme pour le menu, pas de suite de tests dans le dépôt : l'agent déroule cette checklist dans le navigateur avant publication.

1. Victoire, défaite et égalité affichent le bon message, les bonnes cases et le bon Score.
2. Un coup gagnant sur la neuvième case compte comme une victoire, pas une égalité.
3. Une case occupée, un clic pendant le tour de l'Ordinateur ou après la fin ne font rien.
4. Le premier joueur alterne après chaque Partie terminée.
5. Changer de Niveau pendant l'attente de l'Ordinateur ne laisse aucune Boule sur le nouveau plateau, et remet le Score à zéro.
6. Imbattable ne perd dans aucune suite de coups possible, qu'il commence ou non (vérifié par un script jetable).
7. Une Partie se joue entièrement au clavier.
8. Affichage correct à 375, 768, 1280 et 3440 px de large, sans défilement horizontal.
9. Aucune animation avec `prefers-reduced-motion`.
10. Après publication, le jeu s'affiche à l'adresse publique.

## Out of Scope

- Partie à deux joueurs, sur le même écran ou à distance.
- Choix du Pion par le Joueur.
- Variantes de règles ou autre taille de plateau.
- Score conservé d'une visite à l'autre, classement.
- Sons et musique.
