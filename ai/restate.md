# Restate

Source : https://docs.restate.dev (consultée en décembre 2026, Restate ≥ 1.7).
Fiche mémo : à quoi ça sert, comment ça marche, ce qui casse.

## À quoi ça sert

Restate est un **moteur de durable execution** : il fait tourner du code métier
(handlers) jusqu'au bout, malgré les crashs, timeouts, redéploiements et pannes réseau,
**sans** qu'on écrive soi-même de retries, de file de messages, de table d'état ou d'outbox.

Il sert notamment pour :
- les workflows multi-étapes (onboarding, approbations, paiements) ;
- les sagas (compensations en cas d'échec) ;
- les entités avec état et accès concurrents (panier, compte, machine à états) ;
- les jobs de fond, appels différés, timers durables ;
- le traitement d'événements Kafka avec état ;
- les **agents IA durables** (appels LLM et outils non rejoués après un crash).

## Architecture en une image

```
Client ──HTTP/Kafka──► Restate Server ──HTTP/2 (ou Lambda)──► Service endpoint (SDK)
                        │  log durable (Bifrost)                (ton code : TS, Python,
                        │  état K/V, timers, journal             Java/Kotlin, Go, Rust)
                        │  ingress :8080  admin :9070
```

- Le **Restate Server** est un proxy/broker : il reçoit les invocations (ingress), les
  persiste dans son log, puis **pousse** l'exécution vers ton service. Ton service
  n'interroge rien.
- Ton code tourne **dans ton infra** (K8s, conteneur, Lambda, autre serverless) et
  expose un endpoint via le SDK.
- Le serveur peut fonctionner sur un seul nœud ou en cluster (log répliqué, partitions,
  snapshots vers S3).

## Le mécanisme central : journal + replay

1. Chaque opération faite via le **contexte** (`ctx.run`, `ctx.get/set`, appel de service,
   `ctx.sleep`, awakeable…) est enregistrée dans un **journal** par invocation.
2. En cas d'échec (crash, timeout, erreur retryable), Restate relance le handler.
3. Le handler est **rejoué depuis le début** : les opérations déjà journalisées renvoient
   leur résultat enregistré **sans être réexécutées** ; l'exécution réelle reprend à la
   première étape incomplète.

➡️ Conséquence : **le code du handler doit être déterministe**. Tout ce qui n'est pas
déterministe passe par `ctx.run` (ou les helpers du SDK : `ctx.rand`, `ctx.date`…).

**Suspension** : quand un handler attend (sleep, appel d'un autre service, awakeable),
Restate peut le suspendre : le process/Lambda s'arrête, puis le handler est rejoué au
moment de la reprise. On ne paie pas d'attente active, d'où l'intérêt en serverless.

## Les trois types de service

|                  | **Service**                    | **Virtual Object**                                   | **Workflow**                                       |
|------------------|--------------------------------|------------------------------------------------------|----------------------------------------------------|
| État             | aucun                          | K/V isolé **par clé**, conservé indéfiniment         | K/V isolé par instance de workflow                 |
| Concurrence      | illimitée                      | **un seul handler en écriture par clé** (file par clé) + handlers `shared` en lecture | un seul `run` par ID + handlers `shared` |
| Usage typique    | "Extract, Transform, Load (ETL)", sagas, fan-out, jobs      | comptes, paniers, agents avec mémoire, machines à états | approbations, onboarding, processus longs     |
| Particularité    | —                              | sérialise les accès par clé, sans verrou à gérer     | `run` s'exécute **une seule fois par ID** ; durable promises pour signaler le workflow |

Rétention d'un workflow : après la fin de `run`, ses autres handlers restent appelables
24 h par défaut (configurable).

## Primitives à connaître

| Primitive | Rôle |
|---|---|
| `ctx.run(name, fn, retryPolicy?)` | Étape durable : exécute un effet de bord et journalise son résultat |
| `ctx.get / set / clear` | État K/V (Virtual Object / Workflow) |
| `ctx.serviceClient(...).h()` | Appel requête-réponse durable vers un autre handler |
| `ctx.serviceSendClient(...)` / send | Appel asynchrone (fire-and-forget), avec un **délai** possible |
| `ctx.sleep(d)` | Timer durable (survit aux redéploiements) |
| `ctx.awakeable()` | Promesse résolue de l'extérieur par ID (callback, humain dans la boucle) |
| Durable promise (workflow) | Signal entre handlers d'un même workflow |
| `RestatePromise.all/any/race` (TS) | Combinateurs **déterministes** pour la concurrence |
| `ctx.rand.uuidv4()`, `ctx.date.now()` | Aléatoire et horloge déterministes |
| Idempotency-Key (ingress) | Déduplication des requêtes clientes pendant la rétention |
| Kafka subscriptions | Faire invoquer un handler par chaque événement d'un topic |

## Gestion d'erreurs

- **Par défaut, Restate retente toutes les erreurs**, sauf `TerminalError`.
- Politique par défaut côté serveur : backoff exponentiel. Une fois les tentatives
  épuisées, l'invocation est **mise en pause** (`on-max-attempts = "pause"`) ou tuée
  (`"kill"`). Une invocation en pause attend qu'on intervienne via l'UI ou la CLI.
- `TerminalError` = échec métier définitif (entrée invalide, solde insuffisant…). Elle
  remonte à l'appelant, sans retry.
- `ctx.run` accepte sa propre retry policy. Une fois la policy épuisée, il **lève une
  `TerminalError`**, qu'on peut attraper pour compenser.
- **Sagas** : on empile les compensations et on les exécute en ordre inverse sur
  `TerminalError`. Pour une API « one-shot », il faut **enregistrer la compensation AVANT
  l'action** (la confirmation peut être perdue alors que l'action a réussi), avec une clé
  d'idempotence générée par `ctx.rand` et partagée entre l'action et la compensation.
  Les compensations doivent être idempotentes.

## Déploiement et versioning

- Un service est **enregistré** auprès du serveur :
  `restate deployments register <url|lambda-arn>`. Le serveur découvre alors les handlers.
- **Déploiements immuables** : chaque version = un endpoint/URL unique. Les nouvelles
  invocations vont vers la dernière version. Les invocations en cours **terminent sur la
  version où elles ont démarré**, retries compris.
- Lambda : enregistrer une **version publiée**, jamais `$LATEST`. Pour les autres
  plateformes serverless, enregistrer l'URL de révision immuable, pas l'URL de prod mutable.
- Certains environnements ne parlent que HTTP/1.1 : `--use-http1.1` à l'enregistrement.
- Sécurité : protéger l'endpoint du service, qui ne doit être joignable que par Restate
  (**request identity** : clé publique vérifiée par le SDK) et ne pas exposer publiquement
  le port admin 9070.
- Cluster : réplication du log (ex. `RESTATE_DEFAULT_REPLICATION=2` sur 3 nœuds),
  snapshots de partitions vers un stockage objet ; un seul nœud fait l'auto-provision.
- Timeouts serveur ↔ service : **inactivity timeout** (1 min par défaut, sans nouvelle
  entrée de journal → demande de suspension) puis **abort timeout** (10 min par défaut →
  arrêt forcé). Il faut les augmenter si un `ctx.run` dure longtemps.

## ⚠️ Principaux écueils

### Développement

1. **Code non déterministe hors `ctx.run`** : `Math.random()`, `new Date()`, `uuid.v4()`,
   appel HTTP ou DB direct, itération sur une map/set non ordonnée qui déclenche des
   opérations du contexte. Au replay, le chemin change → **journal mismatch (RT0016)**.
2. **Opérations du contexte à l'intérieur de `ctx.run`** (`ctx.get`, `ctx.sleep`, appel de
   service, `ctx.run` imbriqué) : c'est interdit.
3. **Muter une variable externe dans `ctx.run`** et s'en servir ensuite : au replay, la
   closure n'est pas réexécutée, donc la variable n'est pas mise à jour. Il faut **toujours
   utiliser la valeur retournée** par `ctx.run`.
4. **`ctx.run` est at-least-once** : si le process tombe après l'effet mais avant la
   journalisation, l'effet sera réexécuté. Les appels externes doivent être
   **idempotents** (clé d'idempotence générée par `ctx.rand` et passée à l'API).
5. **`Promise.all` natif en TS** sur des promesses Restate : utiliser
   `RestatePromise.all/any/race` pour garder le déterminisme.
6. **Deadlocks entre Virtual Objects** : appels requête-réponse entre handlers exclusifs
   A→B→A (mêmes clés) ou en cycle A→B→C→A. Un handler qui s'appelle lui-même sur la même
   clé bloque aussi. Pour s'en sortir : utiliser `send` ou des handlers `shared`.
   Débloquer en annulant l'invocation (UI/CLI).
7. **Oublier `TerminalError`** pour les erreurs métier : l'invocation est retentée en
   boucle, puis mise en pause.
8. **Valeurs volumineuses** dans le journal ou l'état (gros documents, historiques
   complets) : tout est persisté et répliqué. Mieux vaut stocker une référence.
9. **Handlers très longs** (des jours, des mois) : il faut garder les anciens
   déploiements en vie. Mieux vaut découper le travail en appels différés.

### Déploiement / exploitation

10. **Modifier le code en place sur la même URL** (nouvelle image derrière le même
    endpoint) alors que des invocations sont en cours : changer l'ordre des opérations,
    en ajouter ou en retirer, changer les clés d'état ou les payloads, ou modifier les
    conditions → RT0016. Correctif : **nouvelle URL + nouvel enregistrement**.
11. **Supprimer un ancien déploiement trop tôt** : les invocations qui y ont démarré ne
    peuvent plus se terminer.
12. **Lambda `$LATEST`** ou URL mutable enregistrée : on perd l'immuabilité.
13. **Idempotence de l'ingress mal comprise** : depuis 1.7, l'ingress ajoute une clé
    aléatoire pour ses retries internes, ce qui **ne déduplique pas** les requêtes du
    client. Il faut fournir soi-même `Idempotency-Key`. La rétention des invocations
    terminées suit désormais l'*idempotency retention* : il faut l'ajuster si on comptait
    sur la journal retention.
14. **Timeouts par défaut** trop courts pour des `ctx.run` longs, comme un appel LLM
    lent : l'invocation est suspendue ou abandonnée en boucle.
15. **Invocations en pause** non surveillées : une fois les retries épuisés, elles
    attendent une action manuelle. Il faut les monitorer.

## Intégration d'appels LLM / agents IA

### Pourquoi Restate pour les LLM
- Une réponse LLM journalisée **n'est pas rejouée** après un crash : pas de coût en
  double, et pas de réponse différente qui ferait bifurquer l'agent.
- Les effets des outils ne sont pas dupliqués (pas de double réservation ni de double
  email).
- Les attentes longues (validation humaine) suspendent l'agent **sans consommer de
  compute**.
- Un Virtual Object, avec une clé par session ou utilisateur, fournit **mémoire de
  conversation + sérialisation** des messages d'une même session.

### Deux façons de faire
1. **Intégrations SDK prêtes à l'emploi** :
   - Vercel AI SDK (TS) : `wrapLanguageModel({ model, middleware: durableCalls(ctx, { maxRetryAttempts: 3 }) })`.
   - OpenAI Agents SDK (Python) : `DurableRunner.run(agent, msg)` + outils `@durable_function_tool`.
   - Pydantic AI : `RestateAgent(agent)`. Google ADK : `RestatePlugin()` (+ `RestateSessionService`).
   - Dans les outils, les effets de bord passent par `restate_context().run_typed(...)` (Python).
2. **Boucle d'agent manuelle** : chaque appel LLM dans un `ctx.run("LLM call", ..., { maxRetryAttempts: 3 })`,
   chaque appel d'outil dans un `ctx.run` ou un appel de service. Pour paralléliser les
   outils : `RestatePromise.all`.

### Patterns
- **Human-in-the-loop** : l'outil crée un `ctx.awakeable()`, envoie l'ID au valideur
  dans un `ctx.run`, puis `return approval.promise`. L'agent est suspendu jusqu'à la
  résolution.
- **Multi-agents** : chaque agent spécialiste est un service Restate, exposé comme outil
  via `ctx.serviceClient(agent).run(...)`. Le choix de routage du LLM est journalisé.
- **Sous-workflows** : on extrait la logique d'un outil complexe dans un service dédié.

### Écueils spécifiques LLM
- **Appel LLM hors `ctx.run` ou hors middleware durable** : au replay, nouvel appel,
  nouvelle réponse, autre chemin → mismatch, coût en double.
- **Limiter les retries des appels LLM** (`maxRetryAttempts`) : le défaut « retry
  infini » brûle des tokens sur une erreur persistante (prompt invalide, quota).
  Convertir les 4xx non transitoires en `TerminalError`.
- **Appels parallèles d'outils** : les exemples désactivent `parallelToolCalls` avec les
  frameworks, sauf si on gère soi-même la concurrence via `RestatePromise.all`.
- **Borner la boucle** (`stopWhen: stepCountIs(n)` ou compteur maison) : la durabilité
  rend une boucle infinie… durable.
- **Taille du journal** : chaque réponse LLM et l'historique sont persistés. Attention aux
  gros contextes répétés à chaque tour. Stocker l'historique dans l'état du Virtual
  Object plutôt que le renvoyer en entier dans chaque entrée.
- **Timeouts** : un appel LLM long (raisonnement, gros output) peut dépasser
  l'inactivity timeout d'1 min. Il faut l'augmenter pour ces handlers.
- **Streaming** : le résultat journalisé est la réponse complète. Streamer les tokens vers
  le client passe par un canal à part (pub/sub, SSE), et ce canal n'est pas rejoué.
- **Outils à effets de bord** : ils sont at-least-once. Il faut des clés d'idempotence
  côté API externe.

## Checklist rapide avant mise en prod

- [ ] Tout effet de bord ou valeur non déterministe passe par `ctx.run` / `ctx.rand` / `ctx.date`
- [ ] Les APIs externes sont appelées avec une clé d'idempotence
- [ ] Erreurs métier → `TerminalError` ; retry policies bornées sur les appels coûteux (LLM)
- [ ] Pas d'appel requête-réponse cyclique entre Virtual Objects
- [ ] Déploiements immuables (URL ou version Lambda unique) ; anciens déploiements drainés avant suppression
- [ ] Inactivity/abort timeouts adaptés aux étapes longues
- [ ] Endpoint de service protégé (request identity) ; admin API non exposée
- [ ] `Idempotency-Key` fourni par les clients qui en ont besoin ; rétentions configurées
- [ ] Monitoring des invocations en pause / bloquées (UI, CLI `restate invocations`)
