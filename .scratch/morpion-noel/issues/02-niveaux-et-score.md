# 02: Niveaux et Score

**What to build:** le Joueur choisit la force de l'Ordinateur (Facile, Moyen ou Imbattable) et suit son Score au Niveau affiché pendant sa visite.

**Blocked by:** 01 (Une Partie jouable à la place du menu).

**Status:** resolved

- [x] Le choix du Niveau est au-dessus du plateau, avec Moyen sélectionné à l'ouverture ; il s'utilise aussi au clavier.
- [x] Facile joue une case vide au hasard.
- [x] Moyen gagne s'il le peut, bloque 3 fois sur 4 une menace du Joueur, et joue au hasard sinon.
- [x] Imbattable ne perd dans aucune suite de coups possible, qu'il commence ou non (vérifié par un script jetable, non conservé dans le dépôt).
- [x] Le Score affiche victoires, égalités et défaites, et augmente une seule fois par Partie terminée.
- [x] Changer de Niveau abandonne la Partie sans la compter, remet le Score à zéro et lance une Partie où le Joueur commence.
- [x] Changer de Niveau pendant l'attente de l'Ordinateur ne laisse aucune Boule sur le nouveau plateau.
- [x] Le Score repart à zéro au rechargement ; rien n'est stocké sur l'appareil.
- [x] Rien n'est poussé sur `main`.

## Comments

2026-12-26 : fait dans `index.html`, commité en local, rien de poussé. Vérifié dans Chrome headless par des scripts jetables : toutes les suites de coups contre Imbattable, statistiques de Facile et Moyen, Score, changement de Niveau, clavier, largeurs. Non vérifié : un vrai téléphone et un vrai lecteur d'écran. À juger à l'essai (ticket 04) : à Moyen, le coup « au hasard » peut tomber sur la case menacée, donc une menace est bloquée en pratique environ 8 fois sur 10.
