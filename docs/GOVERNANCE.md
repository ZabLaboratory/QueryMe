# QueryMe — gouvernance et spec ouverte

> **Statut — Dernière vérification : 2026-12-08 (lecture seule GitHub, aucune écriture).**
> Version 0.2.3. 5 issues spec/gouvernance ouvertes, toutes du 2026-08-15.
> Librairie publique consommée par 7 services : tout défaut ici se propage partout.

## Ordre de fermeture recommandé

### #9 — P1 — invariants I1–I9 + vérificateurs mécaniques

Une librairie de sécurité des requêtes sans invariants vérifiés
mécaniquement, c'est de la dette de confiance. **Action :** écrire les
invariants I1–I9 et leurs vérificateurs mécaniques ; les faire tourner en CI.

### #12 — P1 — traçabilité des dix clearances §3.10

**Action :** tracer chaque clearance à sa preuve ; une clearance sans
traçabilité n'est pas une clearance.

### #11 — P1 — trajectoire de version (gel v0.2.2, bump majeur)

**Action :** trancher : lever le gel avec un bump majeur documenté, ou
maintenir le gel en l'expliquant. Blue épingle `v0.2.2` — toute décision
ici impacte Blue, Orion, ZabCanvas, ZabTruth, ZabRanking, ZabAuth, ZabCam.

### #8 — P2 — schéma du manifeste normatif de surface

**Action :** figer le schéma du manifeste de surface exposée.

### #6 — P2 — `[anchor]` ADR 001 persistence lease

**Action :** ancrer le persistence lease dans ADR 001.

## Règle

Tant que #9 n'est pas fermée, aucune affirmation de sécurité sur les
requêtes descriptées n'est prouvée — seulement revendiquée.
