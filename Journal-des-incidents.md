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
