# Concevoir un agent IA autonome

Référence : Anthropic, *Building effective agents* (Schluntz & Zhang, déc. 2024)
https://www.anthropic.com/research/building-effective-agents

> Agent = LLM qui boucle : observer → décider → agir (outil) → lire le résultat → recommencer.
> La qualité vient surtout du système autour du modèle.

## Agent ou workflow ?
- Étapes connues à l'avance → **workflow** (chaînage de prompts, routage, parallélisation, orchestrateur/workers, évaluateur/optimiseur). Plus fiable, moins cher.
- Chemin variable selon le cas → **agent**.
- Commencer simple ; n'ajouter de la complexité que si un échec mesuré le justifie.

## Les briques
1. **Cadrage** : objectif mesurable (définition de « terminé »), périmètre, cas où l'agent doit s'arrêter et escalader vers un humain.
2. **Boucle** : conditions d'arrêt obligatoires (nombre max d'itérations, budget de tokens/coût, timeout, détection des boucles).
3. **Outils** (ACI = Agent-Computer Interface) : noms et descriptions clairs, schémas stricts, peu d'outils sans recouvrement, erreurs exploitables, sorties concises, idempotence. MCP pour les exposer.
4. **Contexte / mémoire** : prompt système (rôle, méthode, format de sortie) ; mémoire de court terme (compaction, élagage) ; mémoire de long terme (notes, RAG) ; chargement à la demande.
5. **Planification** : plan explicite ou liste de tâches ; sous-agents pour isoler des sous-tâches indépendantes.
6. **Vérification** : donner à l'agent un moyen de se contrôler (tests, validation de schéma, LLM-as-judge). C'est le levier de qualité n°1.
7. **Garde-fous** : moindre privilège, sandbox, validation humaine avant toute action irréversible ou externe, contenu lu = donnée et jamais instruction (injection de prompt), budgets.
8. **Évaluation / observabilité** : jeu d'évaluation de 20 à 50 cas réels rejoué à chaque changement ; traces de chaque étape ; métriques (taux de succès, itérations, coût, latence) ; prompts et outils versionnés comme du code.
9. **Modèle** : arbitrer capacité, coût et latence ; modèle fort pour orchestrer, modèle léger pour les sous-tâches.

## Démarche
Prompt + 2 ou 3 outils → jeu d'évaluation tôt → lire les traces des échecs → corriger (le plus souvent les descriptions d'outils ou le prompt) → itérer.
