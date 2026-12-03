# F08 — Phase Réalisation

| Champ | Valeur |
|-------|--------|
| Statut | ✅ Spécifiée |
| Dépend de | F01, F03, F06, F07 |
| Utilisée par | F09, F10, F11 |

## 1. Objectif

À partir d'une spec validée, produire sur la branche de la demande une
modification **conçue, développée, testée, relue et déployée en preview**, sans
intervention humaine, sauf quand un **ajout technique** exige la supervision
de l'équipe tech.

## 2. Décisions

| Sujet | Décision |
|-------|----------|
| Agents | **Architecte → Développeur + testeur → Reviewer**, repris de la Factory, exécutés avec le Claude Agent SDK (TS) sur des **runners GitHub hébergés** (F06). |
| Supervision technique (ADR obligatoire) | Uniquement pour une **nouvelle dépendance npm** ou une **nouvelle variable de configuration / un nouveau secret**. Les évolutions de schéma (dans le schéma de la demande) et les changements transverses **ne nécessitent pas** de supervision : ils sont contrôlés par le Reviewer. |
| Refus du Reviewer | **Boucle Développeur ↔ Reviewer, 3 refus maximum**, puis « En erreur ». |
| Échec des E2E | **Retour au Développeur avec le rapport Playwright, 2 fois maximum**, puis « En erreur ». |
| Tests | **Au moins un test par critère d'acceptation** (unitaire et/ou E2E), vérifié par le Reviewer. Pas de seuil de couverture. |
| Authentification des E2E | **Bypass de test en preview uniquement** (section 6). |

## 3. Déroulé

```
architect ──(ajout technique ?)──oui──► ADR + « En attente équipe tech » (arrêt)
    │ non
    ▼
develop ◄──────── remarques (≤ 3 refus) ────────┐
    │                                          │
    ▼                                          │
review ──── refus ─────────────────────────────┘
    │ OK
    ▼
deploy-preview → e2e ── échec (≤ 2) ──► develop (avec rapport) → review → deploy-preview → e2e
    │ OK
    ▼
« Preview prête »
```

### 3.1 Architecte

- Lit l'US, la documentation du dépôt, le catalogue (F03) et le code existant.
- Rebase la branche sur la branche principale si nécessaire (F14).
- Produit un **plan technique** (fichiers à créer / modifier, entités, écrans,
  tests par critère) ajouté à l'US.
- Si le plan nécessite une **dépendance npm** ou une **nouvelle variable /
  secret** : rédige un **ADR** dans `docs/adr/`, passe la demande **« En
  attente équipe tech »** avec un commentaire non technique, et le workflow
  s'arrête (escalade manuelle en MVP ; l'équipe tech relance après
  approbation de l'ADR sur la PR et ajout éventuel du secret).

### 3.2 Développeur + testeur

- Implémente le plan en suivant le module de référence et les conventions
  (F01).
- Écrit au moins un test par critère d'acceptation.
- Exécute localement dans le runner : lint, typage, tests unitaires, contrôles
  de migration et d'i18n (mêmes contrôles que la CI).
- Committe sur la branche de la demande avec des messages référençant la
  demande.
- **N'ajoute jamais** de dépendance ni de variable de configuration non prévues
  par un ADR approuvé : s'il en découvre le besoin, il s'arrête et repasse par
  l'Architecte.

### 3.3 Reviewer

Relit le diff de la branche et rend un **verdict** (accepté / refusé avec
remarques), publié en review sur la PR. Grille minimale :

| Contrôle | Attendu |
|----------|---------|
| Conformité | Chaque critère d'acceptation est implémenté et couvert par au moins un test |
| Conventions | Structure du module de référence, nommage, i18n, MUI |
| Sécurité | Contrôle des droits côté serveur (F02), requêtes paramétrées, aucun secret dans le code, aucune donnée sensible côté navigateur |
| Périmètre | Aucune modification de `src/server/services/`, du catalogue, de `.github/` ; aucune dépendance ni variable hors ADR approuvé |
| Données | Évolutions de schéma additives dans `d<id>` (F01) |
| Transverse | Tout changement d'un composant partagé, du layout ou de la configuration est justifié par la spec et sans régression visible |

### 3.4 Déploiement de la preview et E2E

- Le runner auto-hébergé construit l'image avec `basePath=/<id>/`, applique les
  migrations du schéma `d<id>` et déploie la preview (F09).
- Les tests Playwright (nouveaux et existants) s'exécutent sur la preview.
- Succès → statut **« Preview prête »** avec un résumé de ce qui a été fait et
  comment le tester.

## 4. Règles de gestion

- **RG-08.1** — Chaque étape publie un **résumé non technique** dans l'issue
  (F05).
- **RG-08.2** — Les compteurs de boucles (refus du Reviewer, échecs E2E) sont
  **par run de Réalisation** ; un affinage (F10) les remet à zéro.
- **RG-08.3** — Les échecs d'infrastructure (runner indisponible, timeout)
  suivent la règle de relance de F06 ; ils ne comptent pas dans les boucles.
- **RG-08.4** — Le modèle et l'effort de chaque agent sont lus dans la
  configuration des agents (F15).
- **RG-08.5** — Les agents n'ont accès ni aux secrets de production ni à la
  base (F03, F15) : ils travaillent à partir du catalogue et du code.

## 5. User stories

- **US-08.1** — En tant que créateur, une fois ma spec validée, je reçois une
  preview testable sans autre action de ma part.
- **US-08.2** — En tant qu'équipe tech, je ne suis sollicitée que lorsqu'une
  demande introduit une dépendance ou une configuration nouvelle.
- **US-08.3** — En tant qu'équipe tech, je trouve dans la PR le plan, l'ADR
  éventuel, les reviews et les résultats de tests.

## 6. Bypass d'authentification pour les E2E

- **RG-08.6** — Actif **uniquement en preview** (désactivé et non compilé en
  production : variable d'environnement absente du déploiement de production,
  et vérification au démarrage qui refuse de démarrer en production si elle
  est présente).
- **RG-08.7** — Le runner envoie un **en-tête secret** (valeur en secret du
  runner auto-hébergé, propre à chaque environnement de preview) indiquant
  l'utilisateur simulé et ses groupes (Utilisateurs, Créateurs, groupes
  métier testés).
- **RG-08.8** — Toute requête portant l'en-tête avec une valeur invalide est
  rejetée (401) et journalisée.

## 7. Critères d'acceptation

```gherkin
Scénario: Réalisation nominale
  Étant donné une spec validée sans ajout technique
  Quand le workflow Réalisation s'exécute
  Alors un plan, le code et des tests sont committés sur la branche de la demande
  Et le Reviewer accepte
  Et la preview est déployée et les E2E passent
  Et le statut passe à "Preview prête"

Scénario: Nouvelle dépendance npm
  Étant donné un plan qui nécessite une nouvelle librairie npm
  Alors un ADR est créé dans docs/adr/
  Et la demande passe "En attente équipe tech"
  Et aucun code n'est développé avant la relance

Scénario: Nouvelle table sans supervision
  Étant donné un plan qui crée une table dans le schéma "d123"
  Alors la réalisation continue sans supervision technique

Scénario: Boucle de review
  Étant donné un Reviewer qui refuse 3 fois
  Alors la demande passe "En erreur"

Scénario: E2E en échec
  Étant donné des tests E2E qui échouent sur la preview
  Alors le Développeur reçoit le rapport et corrige
  Et après 2 échecs supplémentaires la demande passe "En erreur"

Scénario: Un test par critère
  Étant donné une spec avec 4 critères d'acceptation
  Et une modification qui n'en teste que 3
  Alors le Reviewer refuse en indiquant le critère non couvert

Scénario: Bypass absent en production
  Étant donné un déploiement de production
  Quand une requête porte l'en-tête de bypass
  Alors l'en-tête est ignoré et l'authentification Entra ID est exigée
```

## 8. Hors périmètre

- Escalade automatique vers l'équipe tech (F12, post-MVP).
- Tests de performance, d'accessibilité automatisés.
- Seuil de couverture de code.
