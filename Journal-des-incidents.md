# Journal des incidents

Chaque incident signalé sur une version publiée est traité comme en entreprise :

1. une **issue** décrit le problème (milestone de la version corrective) ;
2. un bug en production se corrige dans une branche **`hotfix/<version>`** créée depuis `main`, puis se reporte dans `develop` ;
3. une **nouvelle version** est publiée si nécessaire (tag `vX.Y.Z`) ;
4. le récit est ajouté **ci-dessous**, du plus récent au plus ancien.

## Modèle à recopier

```markdown
### vX.Y.Z — Titre court de l'incident (JJ/MM/AAAA)

- **Issue** : #n
- **Signalé par** : ...
- **Symptôme** : ce que l'utilisateur voyait
- **Cause** : commit fautif (`abc1234`) et explication ; comment on l'a trouvé (ex. git bisect)
- **Correction** : branche `hotfix/X.Y.Z`, PR #n, report dans `develop` par la PR #n
- **Version publiée** : `vX.Y.Z`
- **Ce qu'on retient** : test ajouté, règle ajoutée...
```

## Incidents

*Aucun incident pour le moment.*

## Bugs corrigés avant la v1.0.0

### Bug #2 — Ordre des ex aequo dans le classement

- **Issue** : #2
- **Traité par** : Cedvianney
- **Symptôme** : deux étudiants à égalité (13/20) n'apparaissaient pas dans l'ordre attendu (Bella avant Abena).
- **Cause** : commit fautif `a311c00`, retrouvé automatiquement avec `git bisect run` (le test servait de juge : bon ou mauvais à chaque étape).
- **Correction** : `gestion_notes/classement.py` corrigé, test ajouté dans `tests/test_classement.py`, PR #22 fusionnée dans `develop`.
- **Ce qu'on retient** : un test qui reproduit le bug permet de lancer `git bisect run` sans rien vérifier à la main.

## Incident : note hors de 0 à 20 acceptée en production (v1.0.0 → v1.0.1)

**Constat** (issue #45, ouverte par Bertrand) : avec la ligne « Abena;25;14;13 », la v1.0.0 calculait une moyenne de 17,33 sans rien signaler. Bug présent en production : traitement en hotfix.

**Commandes utilisées**
```bash
git switch main && git pull
git switch -c hotfix/1.0.1            # un hotfix part de main, pas de develop
# 1. test qui échoue (25 et -1 doivent être refusées)
python -m pytest -q tests/test_lecture.py   # 1 failed : le bug est prouvé
git commit -m "test(lecture): une note hors de 0 à 20 doit être refusée"
# 2. correction : lire_csv lève ValueError, la CLI affiche le message (parser.error)
python -m pytest -q                         # 22 passed
git commit -m "fix(lecture): refuser une note hors de 0 à 20 avec un message clair"
# 3. version 1.0.1 + CHANGELOG
git commit -m "chore(release): version 1.0.1"
git push -u origin hotfix/1.0.1
# PR #47 vers main, revue, merge commit, puis :
git switch main && git pull
git tag -a v1.0.1 -m "Version 1.0.1 : correctif note hors de 0 à 20"
git push origin v1.0.1                      # release.yml publie la release v1.0.1
# report du hotfix dans develop par pull request
```

**Correction** : la v1.0.1 refuse une note hors de 0 à 20 avec le message « Note invalide pour Abena : 25 (doit être entre 0 et 20) ». Release v1.0.1 publiée automatiquement, site mis à jour, correctif reporté dans develop. Hotfix repris par Luc en l'absence de Bertrand.

## Incident : le triage IA ne répond plus (service externe retiré)

**Constat** : issue de test #46 ; le workflow « Triage IA des issues » échoue (« jq: parse error ») car le service renvoie une erreur au lieu de JSON.

**Diagnostic** : la documentation GitHub indique que GitHub Models est entièrement retiré depuis le 30 juillet 2026.

**Correction** : workflow désactivé, échec documenté dans la page « Critique de l'automatisation IA ». Leçon : vérifier qu'un service externe existe encore avant de bâtir dessus.
