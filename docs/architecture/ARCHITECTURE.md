# ARCHITECTURE.md — QueryMe — toolkit de requêtes partagé (librairie)

> **Statut — ACTIF jusqu'en août 2026, puis silence — dernière vérification 2026-12-08. README déjà créé et mergé en phase 1 le 2026-12-08 (commit ef594ff ; le repo n'avait AUCUN README).**
> **Version : 0.2.3 (2026-08-15, #13 — borne `LIMIT` contre `SELECT` non borné). Trajectoire gelée : v0.2.2 gelée, bump majeur en discussion (#11).**
> **Dernier commit de code : 2026-08-16 — `feat(tests): add QueryMe arm of the QueryDescriptor contract test (ADR 013 T4) (#15)`**
> **Issues ouvertes : 5 ouvertes (#12, #11, #9, #8, #6 — toutes spec/gouvernance)**
> Dernière vérification : 2026-12-08.
> Mergé le 2026-12-08 dans le cadre de la rework docs (autonomie complète, autorisation Mathias). Ne remplace pas la documentation déjà mergée en phase 1 (README) quand elle existe.

## 1. Ce que c'est

Bibliothèque Python consommée par **tous** les services à DB : schéma de descripteurs (`FROM`/`WHERE`/`JOIN`/`SELECT`/`ORDER`/`LIMIT`, pas de SQL brut), compilateur descripteur → SQLAlchemy `Select`, validateur par whitelist, bornes `LIMIT`. Repo **public**.

## 2. Ce que ce n'est pas

Pas un ORM, pas un service : une librairie importée comme dépendance git-pinnée. Pas une autorisation métier : la whitelist valide la forme, pas le droit d'accès (le droit vit dans les scopes ZabGate).

## 3. Place dans l'écosystème

QueryMe (lib, `src/queryme/` : 6 fichiers) ──▶ ZabTruth + ZabRanking (lecture/écriture) ; ZabAuth, ZabCam, ZabCanvas, Orion, Blue (lecture seule). Dépendance épinglée dans Blue : `queryme @ git+https://github.com/ZabLaboratory/QueryMe.git@v0.2.2`.

## 4. Stack et points d'entrée

- Python, `uv.lock` 237 Ko. Compilateur : `compiler.py` — `compile_query()` vérifié implémenté en v0.2.3 le 2026-12-08 (compile réellement un descripteur en SQLAlchemy `Select`, lève `CompilationError` sur descripteur invalide) ; le « stub » ne concernait que la v0.1.0.
- Tests : bras QueryMe du test de contrat QueryDescriptor (ADR 013 T4, #15, 2026-08-16).

## 5. Contrats

- Descripteurs validés par whitelist ; `LIMIT` borné (#13).
- Contrat QueryDescriptor (ADR 013 T4) testé côté QueryMe (#15).

## 6. Risques connus

**5 issues spec / gouvernance ouvertes, toutes du 2026-08-15, non fermées :**
- **#9 (P1)** — invariants I1–I9 + vérificateurs mécaniques : une lib de sécurité des requêtes sans invariants vérifiés mécaniquement, c'est de la dette de confiance.
- **#12 (P1)** — traçabilité des dix clearances §3.10.
- **#11 (P1)** — trajectoire de version (gel v0.2.2, bump majeur).
- **#8 (P2)** — schéma du manifeste normatif de surface.
- **#6 (P2)** — `[anchor]` ADR 001 persistence lease.
- 4 mois sans commit ; lib publique partagée par 7 services : tout défaut ici se propage partout.

## 7. Documentation

- README.md : déjà créé et mergé en phase 1 le 2026-12-08.
- Complément mergé le 2026-12-08 : `docs/governance/GOVERNANCE.md` — les 5 issues, ce qu'elles bloquent, l'ordre de fermeture.

## 8. Limites honnêtes

- Bus factor 1 (auteur quasi unique : ClodoCapeo) ; 0 star / 0 fork presque partout.
- Aucune vérification live (exécution, CI, déploiement, santé prod) dans cette préparation : les affirmations de production sont rapportées, non vérifiées.
- Les chemins `@../../docs/rules/` et `@../agents/_shared/` cités dans plusieurs CLAUDE.md du groupe sont hors repo : cassés en lecture standalone, à vendre dans le repo ou à supprimer.
