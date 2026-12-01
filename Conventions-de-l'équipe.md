# Conventions de l'équipe

Ces règles ont été décidées en équipe (voir la discussion « Décisions de l'équipe »).

## Branches (GitFlow)

| Branche | Créée depuis | Rôle |
|---|---|---|
| `main` | — | versions publiées uniquement, marquées par un tag `vX.Y.Z` |
| `develop` | `main` | intégration du travail de l'équipe |
| `feature/<numéro>-<sujet>` | `develop` | une fonctionnalité liée à une issue |
| `fix/<numéro>-<sujet>` | `develop` | une correction liée à une issue |
| `release/<version>` | `develop` | préparation d'une version |
| `hotfix/<version>` | `main` | correction urgente d'une version publiée |

Aucun commit direct sur `main` ni sur `develop` : tout passe par une pull request. Pas de `git push --force` sur une branche partagée.

## Messages de commit (Conventional Commits)

Format : `type(portée): description`

Types : `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`, `build`, `perf`, `revert`.

Exemples : `feat(notes): moyenne pondérée`, `fix(cli): avertissement pour un étudiant sans note`.

Un commit = une modification logique. Les branches sont nettoyées avec `git rebase -i develop` avant la revue.

## Vérifications automatiques

- **Hooks** (dans `.githooks/`, à activer une fois avec `git config core.hooksPath .githooks`) :
  - `commit-msg` refuse un message hors format ;
  - `pre-commit` refuse un fichier `.env`, une clé privée ou un fichier de plus de 5 Mo.
- **CI** (`.github/workflows/ci.yml`), sur chaque pull request : `ruff check .`, `pytest` et vérification des messages de commit. Un hook se contourne avec `--no-verify`, la CI non.

## Pull requests et revues

1. La PR vise `develop` et contient `Closes #<numéro>`.
2. Elle est relue par un autre membre, qui laisse de vrais commentaires.
3. Rotation des revues : 1 relit 2, 2 relit 3, 3 relit 4, 4 relit 5, 5 relit 1 ; binôme 4 et 6.
4. Fusion par « Create a merge commit », puis suppression de la branche.
5. L'issue est fermée à la main (le mot-clé `Closes` ne fonctionne que vers `main`).

## Tableau Projects

Chacun déplace ses propres cartes : À faire → En cours → En revue → Terminé.