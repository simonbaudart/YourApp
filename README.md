# YourApp

> Plateforme permettant aux utilisateurs de créer leur propre application.

Ce document est la **source de vérité fonctionnelle** du projet. Il est construit
par itérations successives (questions / réponses) avant l'onboarding des agents
de développement. Chaque itération fait l'objet d'un commit.

## Statut

🟡 Phase de cadrage fonctionnel — aucune ligne de code produite.

**Client pilote :** le client chez qui la Factory d'agents est déjà déployée.

## 1. Vision

YourApp est une **application qui s'auto-génère à partir des prompts de ses
utilisateurs**. L'utilisateur décrit en langage naturel ce dont il a besoin, et
l'application se construit / se modifie elle-même pour y répondre.

Le concept prolonge la **Factory d'agents Claude** déjà déployée chez un client :
aujourd'hui, faire évoluer une application demande de passer par Claude Code.
Demain, l'utilisateur métier formule sa demande **directement dans
l'application**, et un agent Claude (piloté via l'**API Claude**, sans Claude
Code) écrit le code, le teste et le livre.

> En résumé : **une Factory d'agents embarquée dans le produit**, pilotée par des
> utilisateurs non-techniques.

### Principe de répartition des rôles

| Qui | Fait quoi |
|-----|-----------|
| **Équipe technique (nous)** | Développe et maintient les **services backend** : connecteurs ERP et autres systèmes, logique métier réutilisable. |
| **Utilisateur métier** | **Compose** ces services par prompt pour créer son application (écrans, formulaires, tableaux de bord…). |
| **Agent IA (dans le produit)** | Traduit le prompt en **vrai code** (front et back) : assemble les services disponibles et écrit le code complémentaire nécessaire. |

## 2. Utilisateurs cibles

- **Profil principal : utilisateurs non-techniques (no-code).** Aucune notion de
  code attendue ; toute l'expérience doit être guidée.
- **Secteur : clients industriels.** Les applications servent des besoins métier
  de l'industrie et s'appuient sur les systèmes en place (ERP, etc.).

## 3. Fonctionnalités

### 3.1 Création d'application par prompt

- Mode de création principal : **prompt IA conversationnel**, directement depuis
  l'application.
- L'utilisateur itère sur son application par échanges successifs.
- **Périmètre de l'agent : code libre.** L'agent peut écrire du code arbitraire
  (front et back) en plus d'utiliser les services backend du catalogue.
- **Production : code généré puis déployé** (pas de moteur déclaratif
  interprété). Le code de l'application vit dans un dépôt Git.

### 3.2 Une application unique par client, qui évolue

- Chaque client possède **une seule application** qui grandit au fil des prompts
  (nouveaux modules, écrans, fonctionnalités).
- Il n'y a pas de catalogue de multiples applications par client.
- **Démarrage d'un client : template socle.** Toute nouvelle application part
  d'un dépôt modèle TypeScript / Next.js déjà prêt : Clean Architecture, SSO Entra ID,
  layout, panneau chat créateur, CI/CD et environnements de preview. L'agent
  construit ensuite par-dessus.
- **Demandes simultanées : oui.** Plusieurs créateurs peuvent lancer des
  demandes en parallèle ; chaque demande a sa propre feature branch, et l'agent
  rebase / résout les conflits avant le merge.

### 3.3 Cycle de vie d'une modification

Chaque demande du créateur suit un flux de type Git, orchestré par la **suite
d'agents de la Factory existante** (déjà éprouvée) :

1. **Demande** : le créateur formule sa demande dans le panneau chat de l'app.
2. **Clarification** : l'agent pose les questions nécessaires.
3. **Spécification validée** : l'agent rédige une mini-spec (critères
   d'acceptation) que le créateur **valide** avant toute ligne de code.
4. **Développement** : l'agent crée une **feature branch** et y développe la
   modification (code + tests).
5. **Review** : un agent reviewer relit la modification (voir 3.6).
6. **Prévisualisation** : la branche est déployée sur un environnement de
   preview ; le créateur teste.
7. **Publication** : une fois tous les garde-fous passés → **merge** sur la
   branche principale → déploiement en production. La fonctionnalité est
   **provisoire** : ses tables restent dans le schéma de la demande et les
   écrans concernés portent une **pastille**. À la publication, le créateur
   choisit de **conserver ou non les données saisies en preview**.
8. **Intégration** : quand le créateur le décide, la fonctionnalité est
   **intégrée** : ses tables passent dans le schéma principal et la pastille
   disparaît (voir F11).
9. L'historique des versions permet un retour arrière.

#### Suite d'agents (reprise de la Factory existante)

| Agent | Rôle dans le flux |
|-------|-------------------|
| **Analyste / PO** | Clarifie la demande avec le créateur, rédige la user story et les critères d'acceptation (étapes 2-3). |
| **Architecte** | Conçoit la solution, découpe en tâches, rédige un **ADR** si la demande implique un ajout technique. |
| **Développeur + testeur** | Écrit le code et les tests sur la feature branch (étape 4). |
| **Reviewer** | Relit le code : qualité, sécurité, conventions (étape 5). |
| **Finaliser** | Compile la documentation et met à jour les index du dépôt avant le merge. |

#### Traçabilité

- Les agents **écrivent chaque user story en Markdown dans le dépôt** de
  l'application (spec validée, critères d'acceptation, décisions).
- Avec les commits, les PR, les reviews et les ADR, le dépôt constitue le
  **journal d'audit** : qui a demandé quoi, ce qui a été validé, qui a publié.

#### Attente de l'équipe technique

- Quand une demande attend l'équipe tech (issue de service manquant, review
  d'ADR), elle passe **en pause** avec le statut visible « en attente de
  l'équipe technique ».
- Le créateur peut lancer d'autres demandes en parallèle pendant ce temps.
- **Pas de SLA en V1** : l'équipe tech traite en best effort pendant le pilote ;
  les délais réels sont mesurés avant de prendre un engagement.

### 3.4 Interface du créateur

- Le créateur formule ses demandes dans un **panneau chat intégré à
  l'application** elle-même, visible uniquement pour le rôle créateur.
- Le chat permet de suivre l'avancement d'une demande (clarification, spec,
  développement, preview, publication).
- **Notifications : dans l'app uniquement** (V1). Quand une action attend le
  créateur (spec à valider, preview prête, supervision terminée…), un badge et
  un message apparaissent dans le panneau chat.
- **Sélecteur d'environnement / de branche (MVP)** : le créateur peut basculer,
  depuis l'application, entre la **production** et les **environnements de
  preview** des feature branches en cours (voir 3.7).

### 3.5 Rôles et gouvernance

| Rôle | Droits |
|------|--------|
| **Créateur** (côté client) | Peut formuler des demandes d'évolution par prompt, prévisualiser et **publier (merge)**. Peut agir sur toutes les branches, y compris celles des autres créateurs. |
| **Utilisateur** (côté client) | Utilise l'application publiée. Ne peut pas la modifier. |
| **Superviseur technique** (notre équipe) | Valide les modifications qui introduisent un **ajout technique** (voir 3.6). |

### 3.6 Garde-fous avant merge

Une feature branch ne peut être mergée que si **toutes** les conditions
suivantes sont remplies :

1. **Tests automatiques + CI** : l'agent écrit les tests de sa modification ; la
   CI (build, tests, lint) doit être verte.
2. **Agent reviewer** : un second agent relit la modification (qualité,
   sécurité, respect des conventions) et donne son feu vert.
3. **Validation utilisateur** : le créateur teste la preview et confirme que le
   résultat répond à son besoin.
4. **Supervision technique des ajouts techniques** : une modification qui
   introduit une **nouvelle dépendance npm** ou une **nouvelle variable de
   configuration / un nouveau secret** produit un **ADR** (Architecture
   Decision Record) et doit être **approuvée par un superviseur technique** de
   notre équipe. Les évolutions de schéma (additives, dans le schéma de la
   demande) et les changements transverses sont contrôlés par l'agent
   Reviewer, sans supervision (voir F08).

### 3.7 Prévisualisation

- Chaque feature branch est déployée sur un **environnement de preview
  éphémère**, accessible **en sous-chemin d'un domaine de preview unique**
  (ex. `https://preview.<app>/<id-demande>/`), pour limiter le nombre de
  déploiements et la configuration Entra ID (voir F02, F09).
- Le créateur y teste la modification avant de la publier.
- L'environnement est détruit après merge ou abandon de la branche.

#### Changement d'environnement / de branche (MVP)

- Un **sélecteur**, réservé au rôle créateur, liste la production et **toutes
  les feature branches actives**, tous créateurs confondus, avec leur auteur et
  leur statut.
- Choisir une branche **redirige vers l'URL de son environnement de preview**
  (la session SSO est conservée). Chaque preview est autonome.
- Sur une branche, le **panneau chat est lié à cette demande** : les prompts du
  créateur **affinent la feature en cours** (nouveaux commits sur la même
  branche, en repassant par les garde-fous).
- **Tout créateur peut agir sur n'importe quelle branche** : l'affiner, la
  publier ou l'abandonner, qu'il en soit l'auteur ou non.
- Les utilisateurs sans le rôle créateur ne voient que la production.

#### Données en preview et pendant le développement

- La preview (et l'agent pendant le développement) accède aux **données de
  production en lecture seule**.
- Les tables nouvelles ou modifiées par la demande sont créées dans un
  **schéma SQL propre à la demande** (`d<id>.<table>`, ex. `d123.orders`), dans
  la base de l'application. Une demande **ne modifie jamais une table
  existante** (voir F01).
- Le schéma est supprimé à l'abandon de la demande.

### 3.8 Rollback

- Après publication, **le créateur peut revenir à la version précédente** en un
  clic depuis le panneau chat *(post-MVP ; en MVP, rollback par l'équipe
  tech — voir section 7)*.
- **L'équipe technique** peut également déclencher un rollback.
- **Évolutions de schéma additives** : une demande crée ses tables dans son
  propre schéma SQL (`d<id>.<table>`) et ne modifie jamais les tables
  existantes. Un rollback consiste à **redéployer la version précédente du
  code**, qui lit toujours les anciennes tables, restées intactes.
- Les données saisies dans les nouvelles tables entre la publication et le
  rollback sont **perdues** ; les utilisateurs en sont **informés par une
  pastille** sur les écrans concernés tant que la fonctionnalité n'est pas
  **intégrée** (voir F11).
- Les anciennes versions de tables sont supprimées **manuellement par l'équipe
  tech**.

### 3.9 Services backend et connecteurs

- Les services (connecteurs ERP et autres systèmes, logique métier
  réutilisable) sont une **couche de code dans le dépôt de l'application**, et
  non des APIs externes.
- Le code de l'application suit une **structure Clean Code / Clean
  Architecture** : la couche services (et connecteurs) est séparée des couches
  présentation et application, que l'agent compose.
- **V1 : les connecteurs vers les sources externes (ERP, etc.) sont en lecture
  seule.** L'application n'écrit que dans sa propre base de données.
- Selon le client, les connecteurs pointent vers l'**ERP de test** ou l'**ERP de
  production** (toujours en lecture).
- **Connecteur pilote** : lecture directe d'une **base SQL Server existante** du
  client, limitée à une liste de vues autorisées décrites dans un **catalogue
  versionné dans le dépôt** (voir F03).
- Les services sont développés et maintenus par **notre équipe technique** ;
  l'agent les **réutilise** pour construire les fonctionnalités demandées.
- **L'agent a un accès en lecture seule à la couche services.** Il ne peut ni
  la modifier ni y ajouter de service.
- Si une demande nécessite un service ou un connecteur qui n'existe pas,
  l'agent **crée une demande à destination de l'équipe technique** au lieu de
  l'implémenter lui-même.

### 3.10 Escalade vers l'équipe technique

Toutes les interactions avec l'équipe technique passent par **GitHub**, sur le
dépôt de l'application du client :

| Situation | Mécanisme |
|-----------|-----------|
| Service / connecteur manquant | **GitHub Issue** créée par l'agent (besoin, contexte, demande d'origine). |
| ADR à superviser | **Demande de review sur la Pull Request** de la feature branch, adressée à un superviseur technique. |

### 3.11 Données

- Chaque application dispose de sa **propre base de données**, en complément des
  données lues / écrites dans l'ERP et les autres systèmes via les connecteurs.
- Les évolutions de schéma sont **additives**, dans un schéma SQL propre à la
  demande (voir F01) ; elles ne nécessitent pas de supervision technique.

### 3.12 Langues

L'application générée et le panneau chat créateur supportent le **français**,
le **néerlandais** et l'**anglais**. **Chaque client choisit ses langues
actives** à l'onboarding ; seules celles-ci sont exigées (voir F01).

### 3.13 Types d'applications générées

- **Applications métier (CRUD)** : gestion de données, formulaires, listes,
  tableaux de bord.
- Alimentées par des **connecteurs** (ERP et autres systèmes) fournis par
  l'équipe technique.

## 4. Hors périmètre (V1)

- **Applications mobiles natives** (iOS / Android). Le web responsive reste
  possible.
- **Applications publiques / B2C** : uniquement des applications internes pour
  les employés du client.
- **Mode hors-ligne.**
- **Console multi-clients** (back-office Wavenet centralisé) : en V1, le suivi
  passe par GitHub (issues, PR).
- **Plusieurs applications par client.**
- **Modification de la couche services par l'agent.**
- **Écriture vers les systèmes externes** (ERP, etc.) : les connecteurs sont en
  lecture seule.
- **Notifications hors de l'application** (e-mail, Teams).
- **Onboarding automatisé** (script ou portail) : procédure manuelle en MVP.
- **Supervision / alerting** de la production.
- **GitHub App** pour le déclenchement et le suivi des workflows (prévue pour
  une version ultérieure).

## 5. Contraintes techniques & non fonctionnelles

### 5.1 Mode de développement

La plateforme sera développée par des **agents de développement IA** (type
Claude Code) à partir de ce README. Le document doit donc être suffisamment
précis pour servir de spécification exécutable.

### 5.2 Moteur de l'agent embarqué

- L'agent qui code dans le produit est construit avec le **Claude Agent SDK
  (TypeScript)** (le harness de Claude Code en librairie : outils fichiers,
  bash, sous-agents, hooks, permissions), **hébergé par nous**.
- **Exception : le Cadrage tourne dans l'application.** L'agent Analyste
  s'exécute dans le serveur Next.js (Agent SDK TS), pour des échanges en
  **temps réel** (streaming) avec le créateur pendant la clarification.
- Choix motivé par la proximité avec la Factory d'agents existante (même
  harness que Claude Code, réutilisation des pratiques et configurations).
- **Exécution : GitHub Actions** (hors Cadrage). Les étapes Réalisation et
  Publication s'exécutent dans un workflow GitHub Actions sur le dépôt du client
  (déclenché depuis le panneau chat de l'application).
- **Déclenchement et suivi (V1) : token + polling.** L'application déclenche les
  workflows avec un token GitHub et interroge régulièrement leur statut pour
  afficher l'avancement dans le chat. Une **GitHub App** (déclenchement +
  webhooks) est prévue pour une version ultérieure.
- **Découpage des runs : un workflow par phase**, chaque phase se terminant à
  une validation humaine, avec **un job par agent** à l'intérieur :

  | Workflow | Jobs | Se termine par |
  |----------|------|----------------|
  | **1. Cadrage** *(dans l'app, pas dans GitHub Actions)* | Analyste / PO | Spec validée par le créateur → création de la branche et lancement de la Réalisation |
  | **2. Réalisation** | Architecte → Développeur + testeur → Reviewer → déploiement de la preview | Preview à tester (ou supervision technique si ADR) |
  | **3. Publication** | Finaliser → merge → déploiement en production | Version publiée |

  - L'état passe d'un job à l'autre via le dépôt (US Markdown, commits sur la
    feature branch).
  - En cas d'échec, seul le job concerné est relancé (« re-run failed jobs »).
  - Affiner une demande depuis le chat relance le workflow **Réalisation** sur
    la même branche.
  - Chaque job reste sous la limite de 6 h des runners hébergés par GitHub.

### 5.3 Isolation des clients

- **Single-tenant** : chaque client a son propre dépôt, ses propres
  déploiements (production + previews) et sa propre base de données.

### 5.4 Authentification

- Les utilisateurs se connectent via le **SSO Microsoft Entra ID du client**.
- L'app registration est créée **dans le tenant du client**.
- Les rôles applicatifs sont attribués via des **groupes de sécurité Entra ID** :
  un groupe « Utilisateurs » donne accès à l'application, un groupe
  « Créateurs » donne le rôle créateur.
- Un créateur peut demander qu'un écran soit **réservé à certains groupes
  Entra** existants (voir F02).

### 5.5 Coûts IA

- Les appels à l'API Claude sont faits **sur la souscription Anthropic du
  client**, via une **clé API fournie par le client**.
- La consommation est donc facturée directement au client par Anthropic.
- La clé est saisie à l'onboarding et stockée en **secret GitHub Actions** du
  dépôt du client, ainsi qu'en **secret d'hébergement de l'application** (pour
  l'agent Analyste embarqué). Elle n'est jamais exposée au navigateur.
- **Pas de plafond de dépense côté application** : les limites se règlent dans
  la console Anthropic du client.
- **Modèle et effort par agent** : un fichier de configuration dans le dépôt
  fixe le modèle Claude et le niveau d'effort de chaque agent. Le template
  fournit des valeurs par défaut.

### 5.6 Sécurité de l'agent

- **Permissions minimales** : le token de l'agent est limité à la branche de la
  demande. Pas de push sur `main`, pas de modification des workflows GitHub
  Actions ni de la couche services.
- **Aucun secret de production** dans le runner de l'agent : uniquement la clé
  API Claude et les accès en lecture nécessaires, jamais les secrets de
  déploiement.

### 5.7 Plateforme et hébergement

| Élément | Choix par défaut |
|---------|------------------|
| Dépôts de code & CI | **GitHub** (GitHub Actions) |
| Packaging | **Docker** |
| Hébergement | **Conteneurs, pas forcément sur Azure.** Pilote : **Docker sur une VM fournie par le client**, sur son **réseau interne** (DNS et certificats internes), avec reverse proxy pour les sous-chemins de preview |
| Base de l'application | **SQL Server en conteneur sur la VM**, sauvegardé par nous (copie hors VM) |
| Supervision | Aucune en MVP |
| Runners CI/CD | **Runners GitHub hébergés** pour les jobs d'agents (isolés de la prod) ; **runner auto-hébergé sur la VM** pour le déploiement, les tests E2E et le nettoyage |

### 5.8 Stack de l'application générée

| Couche | Technologie |
|--------|-------------|
| Langage | **TypeScript full-stack** |
| Framework | **Next.js** (App Router), Clean Architecture dans `src/server/` |
| UI | **React + MUI** |
| Base de données | **SQL Server**, ORM **Prisma**, schéma SQL par demande |
| Agents | **Claude Agent SDK (TypeScript)** |
| Déploiement | **Un conteneur, une URL** par environnement |

## 6. Questions ouvertes

Points identifiés, non tranchés à ce stade :

1. **Sécurité complémentaire** : restriction réseau du runner et traitement des
   données de prod comme non fiables (anti-injection de prompt) — non retenus
   pour l'instant, à reconsidérer.
2. **SLA de l'équipe technique** : à définir après le pilote, sur base des
   délais mesurés.

## 7. Découpage du MVP en features

Le MVP est découpé en features livrables indépendamment. Chaque feature fait
l'objet d'une spécification complète (objectif, user stories, règles de
gestion, critères d'acceptation, hors périmètre, dépendances), établie et
challengée par interview, dans un **fichier dédié** :
`docs/features/Fxx-<nom>.md`.

**Critère de succès du MVP** : chez le client pilote, un créateur
non-technique fait publier **au moins une vraie fonctionnalité métier de bout
en bout**, sans intervention de notre équipe en dehors de la supervision
technique prévue.

| ID | Feature | Résumé | Dépend de | Statut spec |
|----|---------|--------|-----------|-------------|
| F01 | [Template socle](docs/features/F01-template-socle.md) | Dépôt modèle Next.js / TypeScript (MUI) en Clean Architecture, SQL Server + Prisma, schéma par demande, module CRUD de référence | — | ✅ Spécifiée |
| F02 | [Authentification & rôles](docs/features/F02-authentification-roles.md) | SSO Entra ID (tenant client), groupes Utilisateurs / Créateurs, écrans réservés par groupe, previews en sous-chemin | F01 | ✅ Spécifiée |
| F03 | [Couche services & connecteur pilote](docs/features/F03-couche-services-connecteur-pilote.md) | Base SQL Server du client en lecture directe, vues autorisées + catalogue dans le dépôt | F01 | ✅ Spécifiée |
| F04 | [Onboarding d'un client](docs/features/F04-onboarding-client.md) | Procédure manuelle documentée : VM client, runner, reverse proxy, SQL en conteneur, sauvegardes | F01, F02, F03 | ✅ Spécifiée |
| F05 | [Panneau chat créateur](docs/features/F05-panneau-chat-createur.md) | Panneau latéral, une conversation par demande stockée en issue GitHub, statuts détaillés, cadrage en streaming | F01, F02 | ✅ Spécifiée |
| F06 | [Orchestration des demandes](docs/features/F06-orchestration-demandes.md) | Machine à états (labels GitHub), workflows, agents sur runners GitHub, 1 relance auto puis « En erreur » | F05 | ✅ Spécifiée |
| F07 | [Phase Cadrage](docs/features/F07-phase-cadrage.md) | Analyste embarqué (prompt de la Factory), contexte doc + catalogue + écran courant, spec sans jargon, découpage des grosses demandes | F05 | ✅ Spécifiée |
| F08 | [Phase Réalisation](docs/features/F08-phase-realisation.md) | Architecte → Dev → Reviewer (≤ 3 refus) → preview → E2E (≤ 2 échecs) ; ADR seulement pour dépendance npm ou nouvelle config | F07 | ✅ Spécifiée |
| F09 | [Environnements de preview](docs/features/F09-environnements-preview.md) | Un conteneur par demande sur la VM, schéma `d<id>`, compte SQL dédié, réinitialisation, créateurs uniquement | F08 | ✅ Spécifiée |
| F10 | Sélecteur d'environnement / de branche | Bascule prod ↔ previews, chat lié à la branche, affinage | F09 | 🔲 À spécifier |
| F11 | Publication & intégration | Garde-fous, Finaliser, merge, déploiement (version provisoire avec pastille), puis intégration au schéma principal | F09 | 🔲 À spécifier |
| F12 | Escalade vers l'équipe tech | Issue « service manquant », review d'ADR, mise en pause | F08 | ⏭️ Post-MVP |
| F13 | Rollback | Retour à la version précédente (code + schéma) | F11 | ⏭️ Post-MVP |
| F14 | Demandes parallèles | Plusieurs branches simultanées, rebase et résolution de conflits | F08, F11 | 🔲 À spécifier |
| F15 | Configuration & sécurité des agents | Modèle / effort par agent, permissions du token, secrets du runner | F06 | 🔲 À spécifier |

#### Sortis du MVP (et solution de repli)

| Feature | En MVP à la place |
|---------|-------------------|
| **F12 Escalade automatisée** | L'agent **met la demande en pause et le signale dans le chat** (service manquant ou ADR à superviser). L'équipe tech est prévenue **manuellement** ; la supervision d'ADR se fait sur la PR. |
| **F13 Rollback en 1 clic** | Le rollback est réalisé **par l'équipe tech** (revert + redéploiement, migration down). Pas de bouton côté créateur. |

## Journal des itérations

| # | Date | Sujet |
|---|------|-------|
| 0 | 2026-12-03 | Initialisation du dépôt |
| 1 | 2026-12-03 | Vision, cible, mode de création, types d'apps |
| 2 | 2026-12-03 | Périmètre de l'agent, moteur, structure, cycle de publication |
| 3 | 2026-12-03 | Rôles, garde-fous avant merge, moteur agent, preview |
| 4 | 2026-12-03 | Couche services, données, isolation, plateforme |
| 5 | 2026-12-03 | Couche services en lecture seule, stack .NET/React, chat intégré, flux clarification → spec → review |
| 6 | 2026-12-03 | Suite d'agents, escalade GitHub, SSO Entra ID, clé API client |
| 7 | 2026-12-03 | Template socle, demandes parallèles, client pilote, langues |
| 8 | 2026-12-03 | Exécution GitHub Actions, données de preview, rollback, hors périmètre |
| 9 | 2026-12-03 | Connecteurs en lecture seule, migrations réversibles, notifications in-app, groupes Entra ID |
| 10 | 2026-12-03 | Token + polling, clé API en secret GitHub, US en Markdown comme audit, pause en attente tech |
| 11 | 2026-12-03 | Sélecteur d'environnement / de branche pour le créateur (MVP) |
| 12 | 2026-12-03 | Sélecteur : redirection, toutes les branches, chat lié à la branche, droits partagés |
| 13 | 2026-12-03 | Modèle par agent, pas de plafond applicatif, sécurité du runner |
| 14 | 2026-12-03 | Workflows par phase (Cadrage / Réalisation / Publication), pas de SLA en V1 |
| 15 | 2026-12-03 | Proposition de découpage du MVP en 15 features |
| 16 | 2026-12-03 | Challenge du découpage : F12/F13 post-MVP, critère de succès, connecteur SQL, specs par fichier |
| 17 | 2026-12-03 | Spec F01 Template socle |
| 18 | 2026-12-03 | Spec F02 Authentification & rôles |
| 19 | 2026-12-03 | Spec F03 Couche services ; hébergement Docker sur VM (pas forcément Azure), runner auto-hébergé |
| 20 | 2026-12-03 | Spec F04 Onboarding : procédure manuelle, VM client en réseau interne, sauvegardes par nous |
| 21 | 2026-12-03 | **Révision de stack** : TypeScript / Next.js, Prisma, schéma SQL par demande, Cadrage dans l'app |
| 22 | 2026-12-03 | Spec F05 Panneau chat ; publication provisoire + intégration au schéma principal |
| 23 | 2026-12-03 | Spec F06 Orchestration des demandes |
| 24 | 2026-12-03 | Spec F07 Phase Cadrage |
| 25 | 2026-12-03 | Spec F08 Phase Réalisation ; supervision limitée aux dépendances et à la config |
| 26 | 2026-12-03 | Spec F09 Environnements de preview |
