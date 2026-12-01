## Option choisie
Triage des issues : à l'ouverture d'une issue, le workflow triage-ia.yml envoie le titre et la description à GitHub Models (gpt-4o-mini), qui propose un label et une justification en commentaire.

## Ce qui fonctionne bien
- Aucune clé API à gérer : le jeton GITHUB_TOKEN suffit avec la permission models: read.
- Gain de temps sur les issues simples et claires.
- Le commentaire explique son choix, ce qui aide un nouveau membre à comprendre les labels.

## Limites constatées
- Le modèle peut se tromper ou hésiter sur une issue vague ou mal rédigée.
- Il ne connaît pas le contexte de l'équipe (milestones, priorités, qui travaille sur quoi).
- Il dépend d'un service externe : quota, panne ou changement de modèle peuvent casser le workflow.
- Le contenu des issues est envoyé à un service d'IA : à éviter si un dépôt contient des données sensibles.

## Risques et précautions prises
- Injection : le texte de l'issue est passé en variable d'environnement, jamais inséré dans le script.
- Permissions minimales : contents read, issues write, models read.
- Le label n'est jamais appliqué automatiquement : un humain valide.

## Conclusion
L'IA est utile comme assistant de tri, pas comme décideur. Dans notre équipe, la décision finale reste humaine, et chaque PR déclare l'usage de l'IA.