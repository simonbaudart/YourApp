# F01 — Template socle

| Champ | Valeur |
|-------|--------|
| Statut | ✅ Spécifiée |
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
| Assemblage front / back | **SPA React (Vite) compilée et servie par l'API ASP.NET Core** : un seul conteneur, une seule URL par environnement. |
| Backend | **.NET (C#)**, ASP.NET Core, **Clean Architecture**, EF Core. Version : dernière LTS au moment du développement. |
| Frontend | **React + TypeScript + Vite**, librairie de composants **MUI (Material UI)**. |
| Base de données | **SQL Server** (Azure SQL possible selon l'hébergement). |
| Migrations | EF Core, **réversibles obligatoirement** (Up et Down), testées en CI. |
| Packaging | **Docker** (une image par application). Hébergement en conteneurs, **pas forcément sur Azure** (pilote : Docker sur VM). |
| Tests imposés | **Unitaires back (xUnit)**, **unitaires front (Vitest)**, **E2E (Playwright)** exécutés sur l'environnement de preview. |
| Langue du code | **Anglais** (code, noms, commentaires). |
| Langue des docs (US, ADR) | **Langue du créateur** qui a fait la demande. |
| i18n | Langues **FR / NL / EN supportées** ; **chaque client choisit ses langues actives** à l'onboarding. Seules les langues actives sont exigées. |
| Doc pour les agents | Structure standard : `CLAUDE.md` + `docs/conventions/` + `docs/us/` + `docs/adr/` + `docs/index.md`. |
| Exemple de référence | **Un module CRUD complet** que les agents imitent. |

## 3. Structure du dépôt

```
/
├── CLAUDE.md                     # Point d'entrée des agents : règles, structure, commandes
├── Dockerfile                    # Image unique : build SPA + API
├── docker-compose.yml            # Dev local : app + SQL Server
├── app.config.yml                # Configuration client : langues actives, groupe Créateurs… (voir F04)
├── src/
│   ├── Domain/                   # Entités, règles métier
│   ├── Application/              # Cas d'usage, interfaces, DTO
│   ├── Infrastructure/           # EF Core, persistance, migrations
│   ├── Services/                 # Couche services & connecteurs (équipe tech, lecture seule pour les agents — voir F03)
│   ├── Api/                      # ASP.NET Core : endpoints, auth, hébergement de la SPA
│   └── Web/                      # React + Vite + MUI + i18n
├── tests/
│   ├── Domain.Tests/             # xUnit
│   ├── Application.Tests/        # xUnit
│   └── e2e/                      # Playwright
├── docs/
│   ├── index.md                  # Index du dépôt (tenu à jour par le Finaliser)
│   ├── conventions/              # Conventions de code, nommage, UI, i18n, tests, migrations
│   ├── us/                       # User stories (une par demande)
│   └── adr/                      # Architecture Decision Records
└── .github/workflows/            # CI + workflows Cadrage / Réalisation / Publication (voir F06-F11)
```

Les tests unitaires front (Vitest) sont placés à côté des composants
(`*.test.tsx`).

## 4. Contenu fonctionnel livré par le template

1. **Layout applicatif** MUI : barre supérieure, menu de navigation, zone de
   contenu, responsive.
2. **Emplacements prévus** pour : l'authentification (F02), le panneau chat
   créateur (F05) et le sélecteur d'environnement / de branche (F10).
3. **Page d'accueil** minimale.
4. **Module CRUD de référence** (exemple : *Equipment*) :
   - entité de domaine + règles de validation ;
   - migration réversible ;
   - cas d'usage (lister, consulter, créer, modifier, supprimer) ;
   - endpoints API ;
   - écrans liste (avec tri, filtre, pagination), détail, formulaire ;
   - textes traduits dans les langues supportées ;
   - tests unitaires back et front, test E2E du parcours principal.
5. **i18n** : mécanisme de traduction front (fichiers par langue), langues
   actives lues dans `app.config.yml`, sélection de la langue par
   l'utilisateur.
6. **CI** : build, lint, tests unitaires back et front, vérification des
   migrations (Up puis Down), contrôle des clés de traduction manquantes pour
   les langues actives.

## 5. User stories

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

## 6. Règles de gestion

- **RG-01.1** — Tout nouveau module doit suivre la structure du module de
  référence (couches Domain / Application / Infrastructure / Api / Web).
- **RG-01.2** — Toute migration doit avoir un Down fonctionnel ; la CI applique
  Up puis Down puis Up.
- **RG-01.3** — Tout texte affiché doit passer par l'i18n ; la CI échoue si une
  clé manque dans une langue active.
- **RG-01.4** — Toute fonctionnalité livrée par un agent comprend des tests
  unitaires back et/ou front et au moins un test E2E de son parcours principal.
- **RG-01.5** — Le dossier `src/Services/` n'est pas modifiable par les agents
  (voir F03 et F15).
- **RG-01.6** — Le code est écrit en anglais ; US et ADR dans la langue du
  créateur à l'origine de la demande.

## 7. Critères d'acceptation

```gherkin
Scénario: Création d'une application depuis le template
  Étant donné un nouveau dépôt créé à partir du template
  Quand la CI s'exécute sur la branche principale
  Alors le build, le lint, les tests unitaires et la vérification des migrations passent

Scénario: Démarrage local
  Étant donné un poste avec Docker
  Quand je lance "docker compose up"
  Alors l'application est accessible avec le module de référence fonctionnel

Scénario: Une seule URL par environnement
  Quand l'image Docker est déployée
  Alors l'API et la SPA sont servies par le même conteneur sur la même URL

Scénario: Traduction manquante
  Étant donné un client dont les langues actives sont FR et NL
  Et un nouveau texte présent en FR mais absent en NL
  Quand la CI s'exécute
  Alors la CI échoue en indiquant la clé manquante

Scénario: Langue non active
  Étant donné un client dont les langues actives sont FR et NL
  Quand un texte n'est pas traduit en EN
  Alors la CI passe

Scénario: Migration non réversible
  Étant donné une migration dont le Down échoue
  Quand la CI s'exécute
  Alors la CI échoue
```

## 8. Hors périmètre

- Tests d'intégration back avec base réelle (non retenus pour le MVP).
- Thème graphique personnalisé par client (logo, couleurs) — à challenger avec
  F04.
- Contenu de la couche services (F03), authentification (F02), chat (F05).
