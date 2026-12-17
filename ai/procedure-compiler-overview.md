# Compiler une procédure comme on compile du code — résumé

Ce résumé décrit un compilateur de procédures, lu à travers le prisme d'un compilateur de code source.

Schéma interactif des modules : [artefact « Compilateur de procédures — interactions »](https://claude.ai/artifact/3kA9XeW1hyP1k87c1X3WFW).

---

## 1. L'idée en une phrase

Un document de procédure est traité comme un **programme source écrit en langue naturelle**. Le compilateur le traduit en un **paquet de procédures**, sorte de bytecode déclaratif. Une **machine virtuelle** unique, un interpréteur générique de workflows, exécute ensuite ce paquet.

> **Le modèle extrait et classe ; le code calcule, assemble et vérifie.**

Le modèle de langage ne tient qu'un rôle : celui du **front-end** qui comprend une syntaxe floue. Tout le reste (représentation intermédiaire, édition de liens, émission, vérifications) reste du code classique, déterministe et testable.

## 2. Correspondance terme à terme

| Compilateur de code | Compilateur de procédures | Remarque |
| --- | --- | --- |
| Fichier source | Document de procédure (texte, traitement de texte, PDF…) | Un manuel contient souvent plusieurs procédures : c'est un projet, pas un fichier |
| Préprocesseur, lexer | **P1 Normalisation** → modèle de document normalisé | Découpe en blocs stables, comme des tokens avec leur position |
| Table des symboles | **P2 Glossaire** | Rôles, systèmes, entités : identifiants déclarés une fois, réutilisés partout |
| Découpage en unités de compilation | **P3 Segmentation** | Chaque procédure devient une unité compilable séparément |
| Déclarations globales, types, constantes | **P4a Éléments partagés** | Machines à états, tables de décision, référentiels, modèles de messages |
| Parser → AST / IR | **P4b Extraction des workflows** → fragments d'IR | Seule étape vraiment « intelligente », décomposée en passes étroites |
| Éditeur de liens (linker) | **P5 Liaison** | Résout les renvois et les appels entre procédures ; une référence introuvable est une erreur |
| Génération de code, émission | **P6 Assemblage** | Identifiants dérivés, ordre canonique : sortie reproductible |
| Typage, analyse de flot de contrôle | **P7 Analyse statique** | Accessibilité, terminaison des chemins, boucles bornées, variables affectées avant lecture |
| Linter heuristique | **P8 Analyse sémantique** | Avertissements et suggestions, jamais bloquants par nature |
| Corrections automatiques (quick-fix d'IDE) | **P9 Réparation bornée** | Ne corrige que des erreurs du compilateur, jamais des « bugs » du source |
| Messages d'erreur `fichier:ligne` | Diagnostics localisés (bloc source + citation exacte) | Destinés à l'auteur, avec une question à laquelle répondre |
| Build en échec | Statut « brouillon » | Tant qu'un diagnostic bloquant subsiste |
| Binaire / bytecode | **Paquet de procédures** | Déclaratif, sans code exécutable ; conditions écrites dans un langage d'expressions sûr |
| Machine virtuelle | Interpréteur générique de workflows | Une seule machine pour toutes les procédures ; définition figée pour chaque exécution |
| Bibliothèque standard / appels système | Catalogue d'actions | Interface entre le programme et les systèmes métier |
| Symbole externe non résolu, stub | Action non implémentée + mode dégradé | Le programme tourne quand même : un opérateur réalise l'action à la main, guidé par une indication d'interface |
| Compilation conditionnelle (`#ifdef`, cibles) | Variantes (pays, dates d'activation…) | La couverture de chaque variante est vérifiée |
| Assertions statiques, contrats | Invariants vérifiables | Démontrés statiquement, sinon convertis en gardes à l'exécution |
| API bannies | Invariants d'interdiction | Actions qui ne doivent jamais apparaître dans un workflow |
| Informations de débogage, source maps | Source attachée à chaque élément | Traçabilité de chaque étape jusqu'au paragraphe d'origine |
| Inférence de types | Éléments marqués « déduits » | Toute déduction est explicite, jamais silencieuse |

## 3. Le déroulé, phase par phase

### Front-end : comprendre le source

- **P0 Réception** : hash du fichier et recherche dans le cache. C'est le rôle d'un cache de build : même entrée et même toolchain, donc pas de recompilation.
- **P1 Normalisation** : le document devient une suite de blocs typés (titres, paragraphes, tables, images, commentaires). Les tables restent structurées. Les commentaires de relecture deviennent des diagnostics « point ouvert », comme les `TODO` qu'un linter signale.
- **P2 Glossaire** : construit la table des symboles et y unifie les synonymes, les acronymes et les variantes linguistiques. Ensuite, chaque étape confiée au modèle doit choisir un identifiant dans cette liste fermée, ou répondre « inconnu », ce qui produit un diagnostic. Un identifiant non déclaré est donc une erreur, comme dans un langage typé.
- **P3 Segmentation** : découpe le manuel en unités de compilation. Chaque procédure reçoit une empreinte, ce qui permet la **compilation incrémentale**. Seules les procédures modifiées sont recompilées, comme les seuls fichiers touchés d'un projet.

### Middle-end : construire et relier l'IR

- **P4a** traite les déclarations partagées. Les tables du document sont recopiées par le code, sans reformulation par le modèle.
- **P4b** est le parser. La langue naturelle n'a pas de grammaire formelle, donc le parsing est décomposé en questions fermées : repérer les étapes, les classer, les relier, capter les paramètres. Le code calcule ensuite ce qu'un parser calcule d'habitude : identifiants, durées normalisées, graphe.
- **P5** joue le rôle de l'éditeur de liens. Il résout les références croisées et les appels de sous-workflows, et factorise les passages dupliqués, à la manière de l'élimination de code dupliqué.

### Back-end : émettre et vérifier

- **P6** émet le paquet sous forme canonique : identifiants dérivés, tri, normalisation des chaînes. C'est l'équivalent des **builds reproductibles**.
- **P7** est le vérificateur de types et l'analyseur de flot. Le paquet est un graphe d'états. On y vérifie :
  - l'accessibilité de chaque étape et la terminaison des chemins ;
  - qu'une décision humaine précède toute écriture dans un système ;
  - la conformité des changements d'état aux machines à états déclarées.
- **P8** est un linter sémantique, avec une règle par appel au modèle : « chaque décision a-t-elle une suite en cas de refus ? ».
- **P9** applique des quick-fixes bornés : un nombre maximal d'itérations, puis abandon avec un diagnostic.
- **P10** produit le rapport de build : diagnostics, statut, et **taux d'automatisation** (part des actions implémentées). Ce taux sert de feuille de route pour écrire les connecteurs.

### Runtime

La machine virtuelle charge le paquet actif. Les étapes humaines (décision, tâche) sont des appels bloquants, attendus de façon durable. Les actions sans connecteur sont exécutées en mode dégradé : le programme fonctionne avant que toutes ses dépendances existent.

## 4. Les principes hérités des compilateurs

1. **Erreur du compilateur ≠ bug du programme.** Un compilateur ne réécrit pas votre logique pour qu'elle passe le typage. Ici, une *erreur de compilation* (citation introuvable, référence cassée) peut être réparée par P9. Une *lacune du document* (branche absente, délai « à définir ») produit seulement un diagnostic : la réparation n'a pas le droit d'inventer.
2. **Déterminisme par construction.** Les builds reproductibles reposent sur une toolchain épinglée et des entrées hashées. Ici, deux mécanismes jouent ce rôle :
   - l'**empreinte du compilateur**, qui regroupe le modèle, ses réglages, les prompts, les schémas et les règles ;
   - la **mémoïsation** des appels au modèle.

   Les paramètres d'échantillonnage ne sont pas un levier fiable.
3. **Diagnostics localisés et actionnables.** Chaque message pointe un bloc et une citation, comme `fichier:ligne:colonne`, et pose une question à l'auteur.
4. **Changer de toolchain se mesure.** Un nouveau modèle ou un nouveau prompt crée une nouvelle empreinte. On compare alors les sorties sur un jeu d'évaluation avant de l'adopter, comme on teste une nouvelle version de compilateur sur une base de code de référence.
5. **Niveaux de reproductibilité mesurables** :
   - octet pour octet, via le cache ;
   - même graphe canonique ;
   - mêmes diagnostics.

## 5. Là où l'analogie s'arrête

| Écart | Conséquence pour la conception |
| --- | --- |
| Pas de grammaire formelle : le source est ambigu | Le front-end est un modèle de langage, enfermé dans des tâches étroites à sortie fermée (schéma, énumérations, choix dans une liste) |
| Un parser classique est déterministe, pas un modèle de langage | Mémoïsation, canonicalisation et **vote** entre plusieurs exécutions, comparable à la programmation N-versions ; un désaccord révèle un passage ambigu du document |
| Le source peut contenir des « instructions » | Le document est une donnée : ses instructions sont ignorées et aucune étape confiée au modèle n'a d'effet de bord (protection contre l'injection) |
| Un lexer ne lit pas les images | Classification des images : seuls les diagrammes et tables en image entrent dans l'IR ; les captures d'écran deviennent des indications d'interface |
| Le « programmeur » n'est pas développeur | Les diagnostics parlent métier et posent une question, qui peut alimenter un dialogue |
| Pas de versionnement du binaire | Un nouveau paquet remplace l'ancien, qui est désactivé |

## 6. Questions ouvertes

- Comment corriger une mauvaise segmentation sans dialogue avec l'auteur ?
- Quelle politique adopter si un modèle de repli a servi : refuser le résultat, ou l'accepter en le marquant non reproductible ?
- Quels seuils de reproductibilité viser, et quel coût accepter pour le vote ?
- Quelles règles de déduction autoriser, en liste fermée validée par le métier ?
