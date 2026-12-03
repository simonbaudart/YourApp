# F03 — Couche services & connecteur pilote

| Champ | Valeur |
|-------|--------|
| Statut | ✅ Spécifiée |
| Dépend de | F01 |
| Utilisée par | F07, F08 et toute fonctionnalité générée qui lit des données externes |

## 1. Objectif

Définir la **couche services** maintenue par l'équipe tech et livrer le
**premier connecteur** du client pilote : la lecture, **en lecture seule et en
direct**, de sa **base SQL Server existante**, sur un périmètre de **vues
autorisées**.

## 2. Décisions

| Sujet | Décision |
|-------|----------|
| Source pilote | **Base SQL Server existante** du client. |
| Mode d'accès | **Lecture seule, en direct** (pas de copie, pas de cache). |
| Périmètre exposé | Une **liste de tables / vues autorisées**, déclarée par l'équipe tech. L'agent écrit ses propres requêtes de lecture **dans ce périmètre** via un service générique. |
| Connaissance du schéma par l'agent | Un **catalogue dans le dépôt** décrit les vues autorisées. L'agent n'a **pas besoin d'accès réseau** à la base pour coder. |
| Accès réseau | La base est joignable **depuis l'hébergement de l'application** (production et previews). |

## 3. Structure

```
src/server/services/                # Propriété de l'équipe tech — lecture seule pour les agents
├── abstractions/                   # Interfaces exposées à la couche application
│   └── external-sql-reader.ts      # Service générique de lecture
├── connectors/
│   └── client-sql/                 # Connecteur pilote (driver SQL Server)
│       ├── client-sql-reader.ts    # Implémentation (requêtes paramétrées, contrôle du périmètre)
│       └── catalog.yml             # Catalogue des vues autorisées
└── README.md                       # Mode d'emploi de la couche services pour les agents
```

### Catalogue (`catalog.yml`)

Pour chaque vue / table autorisée :

| Champ | Description |
|-------|-------------|
| `name` | Nom complet (schéma + vue) |
| `description` | Signification métier, dans la langue du client |
| `columns` | Nom, type SQL, nullabilité, description métier |
| `keys` | Clé(s) d'identification, relations utiles avec d'autres vues |
| `volume` | Ordre de grandeur du nombre de lignes (pour guider pagination et filtres) |

## 4. User stories

- **US-03.1** — En tant qu'équipe tech, je déclare dans le catalogue les vues
  de la base client que l'application a le droit de lire, avec leur
  signification métier.
- **US-03.2** — En tant qu'agent développeur, je consulte le catalogue pour
  savoir quelles données externes existent et comment les interroger.
- **US-03.3** — En tant qu'agent développeur, j'utilise le service générique de
  lecture pour afficher des données de la base client dans un écran, sans
  modifier la couche services.
- **US-03.4** — En tant qu'agent analyste, si une demande nécessite une donnée
  absente du catalogue, je le détecte dès le cadrage et je mets la demande en
  pause en le signalant au créateur (escalade manuelle en MVP).

## 5. Règles de gestion

- **RG-03.1** — Le service générique **refuse toute requête** qui porte sur un
  objet absent du catalogue.
- **RG-03.2** — Le service n'exécute **que des lectures** (SELECT) ;
  toute autre instruction est rejetée.
- **RG-03.3** — **Défense en profondeur** : le compte SQL utilisé par
  l'application n'a que le droit `SELECT` sur les vues du catalogue.
- **RG-03.4** — Toutes les requêtes sont **paramétrées** (aucune concaténation
  de valeurs saisies par l'utilisateur).
- **RG-03.5** — Les lectures sont **paginées** et soumises à un **timeout** et à
  un **nombre maximum de lignes** configurables, pour protéger la base source.
- **RG-03.6** — Production et previews lisent la **même base source**, en
  lecture seule.
- **RG-03.7** — Le catalogue et la couche services ne sont modifiés **que par
  l'équipe tech** (contrôle par CODEOWNERS et par les permissions de l'agent,
  F15).
- **RG-03.8** — La chaîne de connexion est un **secret de l'hébergement**,
  jamais présent dans le dépôt ni dans le runner des agents.

## 6. Critères d'acceptation

```gherkin
Scénario: Lecture d'une vue autorisée
  Étant donné la vue "dbo.v_open_orders" déclarée dans le catalogue
  Quand une fonctionnalité lit cette vue avec un filtre et une pagination
  Alors les lignes correspondantes sont retournées

Scénario: Lecture d'un objet non autorisé
  Étant donné la table "dbo.salaries" absente du catalogue
  Quand une fonctionnalité tente de la lire
  Alors la lecture est refusée avec une erreur explicite

Scénario: Tentative d'écriture
  Quand une instruction autre qu'une lecture est soumise au service
  Alors elle est rejetée sans être envoyée à la base

Scénario: Protection de la source
  Étant donné une requête qui dépasse le nombre maximum de lignes ou le timeout
  Alors elle est interrompue et une erreur est remontée à l'écran

Scénario: Donnée manquante détectée au cadrage
  Étant donné une demande qui nécessite une donnée absente du catalogue
  Quand l'agent analyste cadre la demande
  Alors la demande passe en pause avec un message expliquant la donnée manquante
```

## 7. Hors périmètre

- Écriture vers la base du client (V1 : lecture seule).
- Synchronisation / copie des données, cache.
- Autres connecteurs (ERP via API, fichiers…) : ajoutés ensuite par l'équipe
  tech sur le même modèle.
- Accès des agents à la base pendant le développement.
