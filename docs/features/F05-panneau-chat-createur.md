# F05 — Panneau chat créateur

| Champ | Valeur |
|-------|--------|
| Statut | ✅ Spécifiée |
| Dépend de | F01, F02 |
| Utilisée par | F06, F07, F10, F11 |

## 1. Objectif

Offrir au créateur, **dans l'application elle-même**, un espace où il formule
ses demandes, dialogue avec l'agent, suit l'avancement de chaque demande et
agit (valider une spec, tester une preview, publier, abandonner).

## 2. Décisions

| Sujet | Décision |
|-------|----------|
| Forme | **Panneau latéral rétractable** à droite, ouvert depuis un bouton de la barre supérieure. L'application reste visible à côté. |
| Visibilité | Membres du groupe **Créateurs** uniquement (F02). |
| Organisation | **Une conversation par demande** : liste des demandes + fil de la demande sélectionnée. |
| Stockage des messages | **Une issue GitHub par demande** ; chaque message est un commentaire de l'issue. |
| Cadrage | **Temps réel** : l'agent Analyste tourne dans le serveur de l'app et ses réponses sont **streamées** (F07). |
| Réalisation / Publication | Asynchrone (GitHub Actions) : le chat affiche **l'étape en cours et un court résumé non technique par étape terminée**. |
| Pièces jointes | **Non en MVP** (texte uniquement). |
| Notifications | **Dans l'app uniquement** : badge et message dans le panneau. |
| Statuts | **Détaillés** (section 4). |

## 3. Écrans

### 3.1 Liste des demandes

- Toutes les demandes de l'application, **tous créateurs confondus**.
- Pour chaque demande : titre, auteur, statut (pastille de couleur), date de
  dernière activité, indicateur « action requise ».
- Filtres : *Mes demandes* / *Toutes* ; *En cours* / *Terminées*.
- Bouton **« Nouvelle demande »**.

### 3.2 Conversation d'une demande

- Fil des messages (créateurs, agent, événements système), le plus récent en
  bas.
- Bandeau supérieur : titre, statut, auteur, lien vers la preview si elle
  existe.
- **Actions contextuelles** selon le statut (boutons) : *Valider la spec*,
  *Ouvrir la preview*, *Publier*, *Abandonner*… (F07, F10, F11).
- Zone de saisie active uniquement quand la demande attend une entrée du
  créateur (cadrage, affinage).

### 3.3 Badge de notification

- Le bouton du panneau affiche le **nombre de demandes en « action requise »**
  (spec à valider, preview prête, erreur à signaler…).

## 4. Statuts d'une demande

| Statut | Signification | Action requise du créateur |
|--------|---------------|----------------------------|
| **À cadrer** | Demande créée par découpage d'une autre (F07), pas encore commencée | Optionnel (démarrer le cadrage) |
| **En cadrage** | Dialogue en cours avec l'agent Analyste | Oui (répondre) |
| **Spec à valider** | La spec est rédigée | Oui (valider / demander des changements) |
| **En réalisation** | Workflow Réalisation en cours | Non |
| **En attente équipe tech** | Service manquant ou ADR à superviser | Non |
| **Preview prête** | La preview est déployée et testable | Oui (tester, affiner ou publier) |
| **En publication** | Workflow Publication en cours | Non |
| **Publiée** | En production, version provisoire (pastille sur les écrans) | Optionnel (intégrer — F11) |
| **Intégrée** | Fonctionnalité intégrée au schéma principal | Non |
| **Abandonnée** | Demande abandonnée, branche et schéma supprimés | Non |
| **En erreur** | Échec technique non résolu automatiquement | Non (l'équipe tech est sollicitée) |

## 5. Stockage dans GitHub

- **RG-05.1** — Créer une demande crée une **issue GitHub** sur le dépôt de
  l'application, avec un label `yourapp:demande` et un label de statut
  `yourapp:status:<statut>`.
- **RG-05.2** — Chaque message est un commentaire de l'issue. L'application
  publie avec son token ; **l'auteur réel** (nom et identifiant Entra ID du
  créateur, ou nom de l'agent) est enregistré dans un **en-tête de métadonnées
  du commentaire**, et c'est lui que le chat affiche.
- **RG-05.3** — Les agents de Réalisation et de Publication écrivent leurs
  résumés d'étape sous forme de commentaires de la même issue.
- **RG-05.4** — L'application lit les issues et commentaires par **polling**
  (toutes les 10 s lorsque le panneau est ouvert, toutes les 60 s sinon ;
  valeurs configurables), en respectant les limites de l'API GitHub.
- **RG-05.5** — L'issue est liée à la feature branch et à la PR de la demande.

## 6. Règles de gestion

- **RG-05.6** — Le chat est affiché dans la **langue de l'utilisateur** (parmi
  les langues actives) ; l'agent répond dans la langue du créateur.
- **RG-05.7** — Les résumés d'étape sont rédigés **pour un non-technicien**
  (pas de jargon, pas de code).
- **RG-05.8** — **Tout créateur** peut agir sur n'importe quelle demande
  (F10) ; chaque action est tracée avec son auteur dans l'issue.
- **RG-05.9** — Sur un environnement de preview, le panneau ouvre directement la
  conversation de la demande correspondante (F10).
- **RG-05.10** — Abandonner une demande demande une confirmation, ferme l'issue
  et déclenche la suppression de la branche, de la preview et du schéma SQL de
  la demande.

## 7. User stories

- **US-05.1** — En tant que créateur, j'ouvre le panneau depuis n'importe quel
  écran et je lance une nouvelle demande en décrivant mon besoin.
- **US-05.2** — En tant que créateur, je vois toutes les demandes en cours et
  celles qui attendent une action de ma part.
- **US-05.3** — En tant que créateur, je dialogue en temps réel avec l'agent
  pendant le cadrage.
- **US-05.4** — En tant que créateur, je suis l'avancement de la réalisation
  étape par étape, avec des explications compréhensibles.
- **US-05.5** — En tant que créateur, je reprends la conversation d'une demande
  lancée par un collègue.
- **US-05.6** — En tant qu'utilisateur non créateur, je ne vois pas le panneau.

## 8. Critères d'acceptation

```gherkin
Scénario: Nouvelle demande
  Étant donné un créateur connecté
  Quand il ouvre le panneau et crée une demande "Je veux suivre les arrêts machine"
  Alors une issue GitHub est créée avec le label "yourapp:demande"
  Et la demande apparaît dans la liste avec le statut "En cadrage"
  Et l'agent répond en streaming dans la conversation

Scénario: Auteur réel affiché
  Étant donné un message envoyé par le créateur "Marie Dupont"
  Quand un autre créateur ouvre la conversation
  Alors le message est affiché comme écrit par "Marie Dupont"

Scénario: Suivi de la réalisation
  Étant donné une demande "En réalisation"
  Quand l'étape "Développement" se termine
  Alors un résumé non technique de l'étape apparaît dans la conversation dans les 60 secondes

Scénario: Badge d'action requise
  Étant donné deux demandes au statut "Spec à valider" et "Preview prête"
  Alors le bouton du panneau affiche le badge "2"

Scénario: Utilisateur non créateur
  Étant donné un membre du groupe "Utilisateurs" uniquement
  Alors le bouton du panneau n'est pas affiché
  Et les API du chat lui répondent 403

Scénario: Abandon
  Étant donné une demande "Preview prête"
  Quand un créateur clique sur "Abandonner" et confirme
  Alors l'issue est fermée avec le statut "Abandonnée"
  Et la branche, la preview et le schéma de la demande sont supprimés
```

## 9. Hors périmètre

- Pièces jointes (images, fichiers).
- Notifications hors application (e-mail, Teams).
- Webhooks GitHub (polling en MVP).
- Édition ou suppression de messages.
