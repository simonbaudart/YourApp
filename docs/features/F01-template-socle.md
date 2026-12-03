# F01 — Template socle

| Champ | Valeur |
|-------|--------|
| Statut | ✅ Spécifiée (révisée : passage en TypeScript full-stack) |
| Dépend de | — |
| Utilisée par | Toutes les autres features |

## 1. Objectif

Fournir le **dépôt modèle** à partir duquel chaque application client est créée.
Le template doit être **directement opérationnel** (build, tests, déploiement)
et contenir des **conventions explicites et un exemple de référence** pour que
les agents produisent du code homogène.

## 2. Décisions

| Sujet | Décision |
|-------|----------|
| Stack | **TypeScript full-stack avec Next.js** (App Router) : front et back dans la même application. Choix motivé par l'agent Analyste qui tourne dans l'app avec le **Claude Agent SDK (TypeScript)** — voir F05/F07. |
| Assemblage | **Un seul conteneur, une seule URL** par environnement (Next.js en mode standalone). |
| Architecture | **Clean Architecture** dans `src/server/` (domain, application, infrastructure, services) ; présentation dans `src/app/` (App Router). Accès aux données **uniquement côté serveur**. |
| UI | **React + MUI (Material UI)**. |
| Base de données | **SQL Server** (même moteur que la base source du client). |
| ORM | **Prisma**. |
| Évolutions de schéma | **Additives uniquement**, avec un **schéma SQL par demande** (voir section 5). Pas de migration « down ». |
| Packaging | **Docker** (une image par application). Hébergement en conteneurs, **pas forcément sur Azure** (pilote : Docker sur VM). |
| Tests imposés | **Unitaires (Vitest)** back et front, **E2E (Playwright)** exécutés sur l'environnement de preview. |
| Langue du code | **Anglais** (code, noms, commentaires). |
| Langue des docs (US, ADR) | **Langue du créateur** qui a fait la demande. |
| i18n | Langues **FR / NL / EN supportées** ; **chaque client choisit ses langues actives** à l'onboarding. Seules les langues actives sont exigées. |
| Doc pour les agents | Structure standard : `CLAUDE.md` + `docs/conventions/` + `docs/us/` + `docs/adr/` + `docs/index.md`. |
| Exemple de référence | **Un module CRUD complet** que les agents imitent. |

## 3. Structure du dépôt

```
/
├── CLAUDE.md                     # Point d'entrée des agents : règles, structure, commandes
├── Dockerfile                    # Image unique Next.js (standalone)
├── docker-compose.yml            # Dev local : app + SQL Server
├── app.config.yml                # Configuration client : langues actives, auth… (voir F04)
├── prisma/
│   └── schema.prisma             # Modèle de données (schémas SQL par demande)
├── src/
│   ├── app/                      # Next.js App Router : pages, layouts, route handlers
│   ├── components/               # Composants React / MUI partagés
│   ├── i18n/                     # Fichiers de traduction par langue
│   └── server/
│       ├── domain/               # Entités, règles métier
│       ├── application/          # Cas d'usage
│       ├── infrastructure/       # Prisma, persistance
│       ├── services/             # Couche services & connecteurs (équipe tech, lecture seule pour les agents — F03)
│       └── agents/               # Agent Analyste embarqué (F07)
├── tests/
│   ├── unit/                     # Vitest (back) — les tests front sont à côté des composants
│   └── e2e/                      # Playwright
├── docs/
│   ├── index.md                  # Index du dépôt (tenu à jour par le Finaliser)
│   ├── onboarding.md             # Procédure d'onboarding (F04)
│   ├── conventions/              # Conventions : code, nommage, UI, i18n, tests, schéma de données
│   ├── us/                       # User stories (une par demande)
│   └── adr/                      # Architecture Decision Records
└── .github/workflows/            # CI + workflows Réalisation / Publication (F06-F11)
```

## 4. Contenu fonctionnel livré par le template

1. **Layout applicatif** MUI : barre supérieure, menu de navigation, zone de
   contenu, responsive.
2. **Emplacements prévus** pour : l'authentification (F02), le panneau chat
   créateur (F05) et le sélecteur d'environnement / de branche (F10).
3. **Page d'accueil** minimale.
4. **Module CRUD de référence** (exemple : *Equipment*) :
   - entité de domaine + règles de validation ;
   - modèle Prisma et migration additive ;
   - cas d'usage (lister, consulter, créer, modifier, supprimer) ;
   - route handlers / server actions ;
   - écrans liste (tri, filtre, pagination), détail, formulaire ;
   - textes traduits ;
   - tests unitaires, test E2E du parcours principal.
5. **i18n** : fichiers par langue, langues actives lues dans
   `app.config.yml`, sélection de la langue par l'utilisateur.
6. **Chemin de base configurable** (`basePath` Next.js, fixé au build) :
   racine en production, `/<id-demande>/` en preview (F02, F09).
7. **CI** : build, lint, typage, tests unitaires, vérification que les
   migrations sont additives (voir RG-01.2), contrôle des clés de traduction
   manquantes pour les langues actives.

## 5. Évolutions du schéma de données

- **RG-01.2** — Une demande **ne modifie jamais une table existante**. Si elle
  doit changer une table ou en créer une, elle crée la table dans un **schéma
  SQL propre à la demande** : `d<id-demande>.<table>` (ex. `d123.orders`).
- Lorsque la table remplace une version existante, la migration **recopie les
  données** de la version courante dans la nouvelle.
- Le code publié pointe vers la nouvelle version ; **l'ancienne table reste
  intacte**.
- **Rollback** = redéployer la version précédente du code, qui lit toujours
  l'ancienne table. Les données saisies entre-temps dans la nouvelle version
  sont **perdues** (accepté — voir README § Rollback).
- Les anciennes versions de tables sont **supprimées manuellement par l'équipe
  tech**.
- La CI refuse toute migration contenant `ALTER` ou `DROP` sur une table
  existante hors du schéma de la demande.

## 6. User stories

- **US-01.1** — En tant qu'équipe tech, je veux créer une nouvelle application
  client à partir du template et obtenir une application qui build, passe la CI
  et démarre sans modification.
- **US-01.2** — En tant qu'agent développeur, je veux un `CLAUDE.md` et des
  conventions explicites pour savoir où et comment écrire le code d'une
  nouvelle fonctionnalité.
- **US-01.3** — En tant qu'agent développeur, je veux un module CRUD de
  référence pour reproduire la même structure (couches, tests, i18n) sur une
  nouvelle entité.
- **US-01.4** — En tant que développeur de l'équipe tech, je veux lancer
  l'application en local avec une seule commande (`docker compose up`).

## 7. Règles de gestion

- **RG-01.1** — Tout nouveau module suit la structure du module de référence
  (domain / application / infrastructure / présentation).
- **RG-01.2** — Évolutions de schéma additives, dans un schéma SQL par demande
  (section 5).
- **RG-01.3** — Tout texte affiché passe par l'i18n ; la CI échoue si une clé
  manque dans une langue active.
- **RG-01.4** — Toute fonctionnalité livrée par un agent comprend des tests
  unitaires et au moins un test E2E de son parcours principal.
- **RG-01.5** — Le dossier `src/server/services/` n'est pas modifiable par les
  agents (F03, F15).
- **RG-01.6** — Le code est écrit en anglais ; US et ADR dans la langue du
  créateur à l'origine de la demande.
- **RG-01.7** — Aucun accès base de données ni secret côté navigateur : tout
  passe par le serveur Next.js.

## 8. Critères d'acceptation

```gherkin
Scénario: Création d'une application depuis le template
  Étant donné un nouveau dépôt créé à partir du template
  Quand la CI s'exécute sur la branche principale
  Alors le build, le lint, le typage, les tests unitaires et les contrôles de migration passent

Scénario: Démarrage local
  Étant donné un poste avec Docker
  Quand je lance "docker compose up"
  Alors l'application est accessible avec le module de référence fonctionnel

Scénario: Une seule URL par environnement
  Quand l'image Docker est déployée
  Alors le front et le back sont servis par le même conteneur sur la même URL

Scénario: Traduction manquante
  Étant donné un client dont les langues actives sont FR et NL
  Et un nouveau texte présent en FR mais absent en NL
  Quand la CI s'exécute
  Alors la CI échoue en indiquant la clé manquante

Scénario: Langue non active
  Étant donné un client dont les langues actives sont FR et NL
  Quand un texte n'est pas traduit en EN
  Alors la CI passe

Scénario: Migration destructive refusée
  Étant donné une migration qui modifie une table existante hors du schéma de la demande
  Quand la CI s'exécute
  Alors la CI échoue

Scénario: Nouvelle version de table
  Étant donné la table "dbo.orders" existante
  Et une demande 123 qui ajoute une colonne aux commandes
  Quand la migration de la demande s'applique
  Alors la table "d123.orders" est créée avec les données de "dbo.orders" et la nouvelle colonne
  Et "dbo.orders" est inchangée
```

## 9. Hors périmètre

- Tests d'intégration avec base réelle (non retenus pour le MVP).
- Thème graphique personnalisé par client (logo, couleurs).
- Contenu de la couche services (F03), authentification (F02), chat (F05).
