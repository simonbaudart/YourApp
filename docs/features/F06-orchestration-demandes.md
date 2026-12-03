# F06 — Orchestration des demandes

| Champ | Valeur |
|-------|--------|
| Statut | ✅ Spécifiée |
| Dépend de | F05 |
| Utilisée par | F07, F08, F09, F10, F11 |

## 1. Objectif

Faire avancer une demande de bout en bout : traduire les actions du créateur
en opérations GitHub (issue, branche, PR, workflows), suivre l'exécution des
workflows et refléter l'état dans le chat.

## 2. Décisions

| Sujet | Décision |
|-------|----------|
| Source de vérité de l'état | **GitHub** : le statut est un **label de l'issue** (`yourapp:status:<statut>`). L'application ne stocke pas l'état des demandes. |
| Déclenchement | **Token GitHub** de l'application + `workflow_dispatch` (GitHub App en version ultérieure). |
| Suivi | **Polling** de l'API GitHub (issues, commentaires, runs). |
| Runners des agents | **Runners GitHub hébergés** pour les jobs d'agents (Architecte, Développeur, Reviewer, Finaliser) : isolés de la VM de production et de ses secrets. |
| Runner auto-hébergé | Uniquement pour **déployer** (preview, production), lancer les **tests E2E** et **nettoyer** (preview, schéma). |
| Échec d'un job | **Une relance automatique**, puis statut **« En erreur »** ; un créateur peut cliquer **« Relancer »**. |
| Parallélisme | **Illimité** entre demandes ; **un seul run à la fois par demande**. |

## 3. Cycle de vie (machine à états)

```
                 ┌──────────────────── Abandonner (depuis tout statut non terminal) ───────────────┐
                 │                                                                                   ▼
Nouvelle demande → En cadrage ⇄ Spec à valider → En réalisation → Preview prête → En publication → Publiée → Intégrée
                                                    │      ▲            │  (affiner)
                                                    ▼      │            └──────► En réalisation
                                           En attente équipe tech
                         (tout statut « en cours ») ──échec x2──► En erreur ──Relancer──► statut précédent
                                                                                              Abandonnée
```

| Transition | Déclencheur | Opérations |
|------------|-------------|------------|
| → En cadrage | Créateur : « Nouvelle demande » | Création de l'issue (F05) ; l'agent Analyste démarre dans l'app (F07). |
| → À cadrer | Agent Analyste (découpage accepté) | Création d'une issue par demande issue du découpage (F07). |
| À cadrer → En cadrage | Créateur : « Démarrer » | Reprise du cadrage par l'Analyste. |
| En cadrage → Spec à valider | Agent Analyste | Spec publiée en commentaire de l'issue. |
| Spec à valider → En cadrage | Créateur : « Demander des changements » | Reprise du dialogue. |
| Spec à valider → En réalisation | Créateur : « Valider la spec » | Création de la branche `demande/<id>-<slug>`, commit de l'US dans `docs/us/`, **PR brouillon** liée à l'issue, `workflow_dispatch` de **Réalisation**. |
| En réalisation → Preview prête | Workflow Réalisation | Fin des jobs : architecte, développement, review, déploiement de la preview, E2E. |
| En réalisation → En attente équipe tech | Workflow Réalisation | Service manquant ou ADR à superviser (escalade manuelle en MVP). |
| En attente équipe tech → En réalisation | Équipe tech | Relance manuelle du workflow une fois le point traité. |
| Preview prête → En réalisation | Créateur : message d'affinage (F10) | Commentaire + `workflow_dispatch` de Réalisation sur la même branche. |
| Preview prête → En publication | Créateur : « Publier » | `workflow_dispatch` de **Publication** (F11). |
| En publication → Publiée | Workflow Publication | Merge, déploiement en production. |
| Publiée → Intégrée | Créateur : « Intégrer » | Workflow d'intégration (F11). |
| * → Abandonnée | Créateur : « Abandonner » | Fermeture de l'issue et de la PR, workflow de **nettoyage** (branche, preview, schéma SQL). |
| * → En erreur | Workflow | Deuxième échec d'un job (section 5). |
| En erreur → statut précédent | Créateur : « Relancer » | Relance du workflow interrompu. |

## 4. Workflows GitHub Actions

| Workflow | Entrée | Jobs | Runner |
|----------|--------|------|--------|
| `realisation.yml` | id de la demande | `architect` → `develop` → `review` | GitHub hébergé |
| | | `deploy-preview` → `e2e` | Auto-hébergé |
| `publication.yml` | id de la demande | `finalize` | GitHub hébergé |
| | | `merge` → `deploy-production` | Auto-hébergé |
| `integration.yml` | id de la demande | `integrate-schema` → `deploy-production` | Auto-hébergé |
| `cleanup.yml` | id de la demande | `remove-preview` → `drop-schema` → `delete-branch` | Auto-hébergé |

- **RG-06.1** — Chaque workflow met à jour le **label de statut** de l'issue au
  début et à la fin, et publie un **résumé d'étape** en commentaire (F05).
- **RG-06.2** — Chaque run porte l'id de la demande dans son nom
  (`run-name`), pour que l'application retrouve les runs d'une demande.
- **RG-06.3** — `concurrency` : un groupe par demande, **sans annulation** du
  run en cours ; une action reçue pendant un run est mise en file.
- **RG-06.4** — L'état entre jobs transite par le **dépôt** (commits sur la
  branche de la demande, US, ADR) et par l'issue.

## 5. Gestion des échecs

- **RG-06.5** — Quand un job échoue au premier essai, un job final
  (`if: failure()`) relance les jobs en échec **une fois** (« re-run failed
  jobs »).
- **RG-06.6** — Au deuxième échec, le statut passe à **« En erreur »** avec un
  commentaire non technique pour le créateur et le détail technique (lien vers
  le run) pour l'équipe tech.
- **RG-06.7** — En MVP, l'équipe tech n'est **pas alertée automatiquement** :
  le créateur la prévient (escalade manuelle).
- **RG-06.8** — « Relancer » n'est proposé que sur une demande « En erreur ».

## 6. Accès GitHub de l'application

- **RG-06.9** — Token **fine-grained** limité au dépôt du client, avec les
  permissions : Issues (lecture/écriture), Pull requests (lecture/écriture),
  Contents (lecture/écriture — création de branche et commit de l'US), Actions
  (lecture/écriture — dispatch et suivi), Metadata (lecture).
- **RG-06.10** — La branche principale est **protégée** : le token de l'app ne
  peut pas y pousser directement ; seul le workflow Publication merge, après
  vérification des garde-fous.
- **RG-06.11** — Les actions du créateur sont **contrôlées côté serveur** selon
  le statut courant (ex. « Publier » refusé si la demande n'est pas « Preview
  prête »).
- **RG-06.12** — Le polling respecte les limites de l'API GitHub : requêtes
  conditionnelles (ETag) et intervalle allongé quand le panneau est fermé.

## 7. User stories

- **US-06.1** — En tant que créateur, quand je valide une spec, la réalisation
  démarre sans autre action de ma part.
- **US-06.2** — En tant que créateur, je vois le statut de chaque demande se
  mettre à jour automatiquement.
- **US-06.3** — En tant que créateur, si une étape échoue deux fois, je suis
  informé clairement et je peux relancer.
- **US-06.4** — En tant qu'équipe tech, je retrouve pour chaque demande son
  issue, sa branche, sa PR et ses runs, reliés entre eux.

## 8. Critères d'acceptation

```gherkin
Scénario: Validation de la spec
  Étant donné une demande 123 au statut "Spec à valider"
  Quand un créateur clique sur "Valider la spec"
  Alors la branche "demande/123-<slug>" est créée avec l'US dans docs/us/
  Et une PR brouillon liée à l'issue 123 est ouverte
  Et le workflow Réalisation est lancé pour la demande 123
  Et le statut passe à "En réalisation"

Scénario: Relance automatique
  Étant donné le job "develop" qui échoue au premier essai
  Alors il est relancé automatiquement une fois

Scénario: Passage en erreur
  Étant donné le job "develop" qui échoue deux fois
  Alors le statut passe à "En erreur"
  Et un commentaire explique la situation au créateur
  Et le bouton "Relancer" est disponible

Scénario: Demandes parallèles
  Étant donné deux demandes validées en même temps
  Alors leurs workflows Réalisation s'exécutent en parallèle

Scénario: Une action à la fois par demande
  Étant donné une demande dont le workflow Réalisation est en cours
  Quand un créateur envoie un message d'affinage
  Alors le nouveau run démarre après la fin du run en cours

Scénario: Action refusée
  Étant donné une demande "En réalisation"
  Quand un appel "Publier" est envoyé à l'API
  Alors il est refusé
```

## 9. Hors périmètre

- GitHub App et webhooks (polling en MVP).
- Alerting automatique de l'équipe tech.
- Plafond de demandes simultanées.
