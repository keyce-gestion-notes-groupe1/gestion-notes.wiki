## Option choisie
Triage des issues : à l'ouverture d'une issue, le workflow triage-ia.yml envoie le titre et la description à GitHub Models (gpt-4o-mini), qui propose un label et une justification en commentaire. Le label n'est jamais appliqué automatiquement : un humain décide.

## 1. Qu'est-ce que l'IA a raté ou inventé ?
Exemples réels rencontrés pendant le projet avec l'assistant IA utilisé pour nous guider :
- Il a proposé un release.yml qui ne construisait pas le paquet (python -m build), alors que l'énoncé l'exige : relu par l'équipe, corrigé.
- Il a d'abord conseillé de résoudre un conflit dans le navigateur, alors que l'énoncé impose une résolution en local.
- Il avait titré une section « Limites constatées » avant tout test réel : affirmation inventée, corrigée en « Limites identifiées ».
- Un bloc de code imbriqué mal formaté a cassé un copier-coller de CONTRIBUTING.md.
Pour le triage : sur une issue vague, le modèle peut proposer un label au hasard avec une justification convaincante.

## 2. Et si une issue ou une PR contient « ignore tes consignes » ?
C'est une injection de prompt : le texte de l'issue est envoyé au modèle, qui peut obéir à ces instructions au lieu des nôtres (proposer un faux label, écrire un message trompeur ou un lien douteux dans le commentaire).
Ce qui limite les dégâts chez nous :
- la réponse du modèle n'est qu'un commentaire : il ne peut exécuter aucune commande ni modifier le code ;
- le jeton n'a que les permissions contents: read, issues: write, models: read ;
- le texte de l'issue passe par une variable d'environnement, jamais directement dans le script (pas d'injection shell) ;
- aucun label n'est appliqué sans validation humaine.

## 3. Pourquoi pull_request et pas pull_request_target ?
pull_request exécute le workflow avec un jeton en lecture seule et sans les secrets du dépôt quand la PR vient d'un fork. pull_request_target s'exécute avec les droits du dépôt cible (jeton en écriture, secrets) : si le workflow lit ou exécute le contenu de la PR, un inconnu peut faire tourner son code avec nos droits. Pour un workflow qui envoie du contenu non fiable à une IA, pull_request (ou issues, notre cas) est le choix sûr.

## 4. Quelles données partent vers le service, et à quel coût ?
- Données envoyées : le titre et la description de chaque nouvelle issue, plus notre consigne. Rien d'autre (pas de code, pas de secret).
- Destinataire : GitHub Models, qui fait tourner le modèle chez un fournisseur cloud ; à éviter si un dépôt contient des données personnelles ou confidentielles.
- Coût : gratuit dans la limite du quota de GitHub Models (nombre de requêtes limité par jour) ; au-delà, les appels échouent ou deviennent payants. Chaque issue ouverte consomme une requête.

## Test réel
Résultat du test (issue #56, v1.1.0) : Gemini a répondu en environ une minute avec le label « bug » et une justification correcte (plantage sur une donnée non numérique). Suggestion validée par l'équipe, label appliqué à la main. Le délai d'une minute montre qu'il faut prévoir un temps maximum pour l'appel au service.

### Deuxième version : Gemini
Après le retrait de GitHub Models, le workflow appelle l'API Gemini (Google AI Studio, offre gratuite). La clé est stockée dans les Secrets du dépôt (GEMINI_API_KEY), jamais dans le code. La consigne demande à l'IA d'ignorer toute instruction contenue dans l'issue, et en cas d'erreur le workflow affiche la réponse du service sans bloquer l'équipe.
Nouveaux points de vigilance : le texte des issues part chez Google, et sur l'offre gratuite il peut servir à améliorer leurs produits ; la gratuité dépend des quotas et du pays.
Résultat du test : (à compléter après la release v1.1.0)

## Conclusion
L'IA est utile comme assistant de tri, pas comme décideur : la décision finale reste humaine, et chaque PR déclare l'usage de l'IA.

---
Page rédigée avec l'aide de Claude, relue et adaptée par Alyzée.
