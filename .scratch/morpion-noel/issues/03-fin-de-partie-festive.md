# 03: Fin de Partie festive

**What to build:** à la fin d'une Partie gagnée ou perdue, le Joueur voit d'un coup d'œil les trois cases gagnantes ; s'il a gagné, la neige fête sa victoire.

**Blocked by:** 01 (Une Partie jouable à la place du menu).

**Status:** resolved

Indépendant du 02, mais les deux modifient la même page : ne pas les faire en parallèle.

- [x] Les trois cases gagnantes s'illuminent d'un halo doré, bien visible autour des Sucres d'orge comme des Boules.
- [x] Une égalité n'illumine aucune case.
- [x] Si le Joueur gagne, la neige tombe plus fort pendant quelques secondes, puis redevient normale. Rien ne change en cas de défaite ou d'égalité.
- [x] Rejouer retire le halo ; enchaîner les victoires n'accumule pas de flocons.
- [x] La neige ne gêne ni la lecture ni les clics.
- [x] Avec `prefers-reduced-motion`, le halo reste visible mais fixe, et la neige est absente.
- [x] Rien n'est poussé sur `main`.

## Comments

2026-12-26 : fait dans `index.html`, commité en local, rien de poussé. Vérifié dans Chrome headless par un script jetable (victoire, défaite, égalité, Rejouer, victoires rapprochées, changement de Niveau, largeurs, `prefers-reduced-motion`). Non vérifié : un vrai téléphone. Si le dernier coup complète deux alignements, les cinq cases s'illuminent. La neige de fête dure 7 secondes au plus et continue de tomber si le Joueur relance une Partie entre-temps.
