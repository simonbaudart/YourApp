# F07 — Phase Cadrage

| Champ | Valeur |
|-------|--------|
| Statut | ✅ Spécifiée |
| Dépend de | F03, F05, F06 |
| Utilisée par | F08 |

## 1. Objectif

Transformer la demande en langage naturel d'un créateur en une **spécification
validée** (user story, critères d'acceptation, écrans, données), par un
dialogue **en temps réel** avec l'**agent Analyste embarqué dans
l'application**.

## 2. Décisions

| Sujet | Décision |
|-------|----------|
| Exécution | Agent Analyste dans le **serveur Next.js**, avec le **Claude Agent SDK (TypeScript)**, réponses **streamées** dans le chat. |
| Comportement | **Repris de l'agent Analyste / PO de la Factory**, adapté à un interlocuteur **non technique**. |
| Contexte consulté | **Documentation du dépôt** (index, US, ADR, conventions), **catalogue des données** (F03) et modèle Prisma, **écran courant** du créateur. |
| Format de la spec | **User story + critères d'acceptation en langage courant + description des écrans et des données**. Le Gherkin est généré pour les agents, **pas montré** au créateur. |
| Demande trop grosse | L'Analyste **propose un découpage** en plusieurs demandes, cadre la première et crée les autres au statut **« À cadrer »**. |

## 3. Déroulé

1. Le créateur décrit son besoin (statut **En cadrage**).
2. L'Analyste analyse le contexte et pose ses questions, **regroupées** autant
   que possible.
3. Il vérifie la faisabilité dans le périmètre (section 5).
4. Il présente la spec (statut **Spec à valider**).
5. Le créateur **valide** → F06 enclenche la Réalisation ; ou **demande des
   changements** → retour à l'étape 2.

## 4. Contenu de la spec

### Présenté au créateur

| Rubrique | Contenu |
|----------|---------|
| Titre | Court, métier |
| User story | « En tant que…, je veux…, afin de… » |
| Critères d'acceptation | Liste en langage courant, vérifiables |
| Écrans | Pour chaque écran : nouveau ou modifié, rôle, champs/colonnes, actions, groupes autorisés (F02) |
| Données | Données lues dans la base client (vues du catalogue), données créées/modifiées dans l'application |
| Hors périmètre | Ce qui ne sera pas fait dans cette demande |

### Ajouté pour les agents (non affiché)

- Critères d'acceptation en **Gherkin**.
- Références techniques : vues du catalogue, entités Prisma concernées,
  écrans existants impactés.

À la validation, l'ensemble est écrit dans `docs/us/<id>-<slug>.md` sur la
branche de la demande (F06), dans la langue du créateur.

## 5. Règles de gestion

- **RG-07.1** — L'Analyste **ne produit pas de code** et n'a **aucun droit
  d'écriture** : outils en lecture seule sur la documentation embarquée et le
  catalogue, plus les outils de dialogue (poser une question, proposer la
  spec, proposer un découpage).
- **RG-07.2** — La documentation consultée est celle de la **version déployée**
  (production : branche principale ; preview : branche de la demande),
  embarquée dans l'image.
- **RG-07.3** — **Écran courant** : le panneau transmet la route, le titre de la
  page et le module affiché au moment où le créateur écrit.
- **RG-07.4** — Détection précoce, **avant la spec** :
  - donnée absente du catalogue → demande **En attente équipe tech** (F03),
    avec explication ;
  - besoin hors périmètre V1 (écriture vers l'ERP, application mobile, accès
    externe…) → l'Analyste l'explique et propose une alternative dans le
    périmètre si elle existe ;
  - restriction à un groupe Entra inexistant ou non assigné → signalé (F02).
- **RG-07.5** — **Découpage** : si la demande dépasse ce qui peut être réalisé
  et testé raisonnablement en une fois, l'Analyste propose une liste de
  demandes ordonnées ; après accord du créateur, il crée les issues
  correspondantes au statut **« À cadrer »** et poursuit sur la première.
- **RG-07.6** — L'Analyste répond dans la **langue du créateur** et évite tout
  jargon technique.
- **RG-07.7** — La conversation est persistée **message par message** dans
  l'issue (F05) : un créateur peut quitter et reprendre plus tard, ou un autre
  créateur peut reprendre ; l'Analyste repart de l'historique de l'issue.
- **RG-07.8** — Le modèle et le niveau d'effort de l'Analyste sont lus dans la
  configuration des agents (F15).

## 6. User stories

- **US-07.1** — En tant que créateur, je décris mon besoin avec mes mots et
  l'agent me pose les bonnes questions.
- **US-07.2** — En tant que créateur, je relis une spec compréhensible (sans
  jargon) avant que quoi que ce soit ne soit développé.
- **US-07.3** — En tant que créateur, je peux dire « ajoute un filtre ici » en
  étant sur l'écran concerné, et l'agent comprend de quel écran je parle.
- **US-07.4** — En tant que créateur, je suis prévenu tout de suite si ma
  demande nécessite une donnée qui n'est pas encore disponible.
- **US-07.5** — En tant que créateur, face à un gros besoin, je reçois une
  proposition de découpage en étapes.

## 7. Critères d'acceptation

```gherkin
Scénario: Cadrage nominal
  Étant donné un créateur qui demande "Je veux suivre les arrêts machine par ligne"
  Quand l'Analyste a obtenu les réponses à ses questions
  Alors une spec avec user story, critères, écrans et données est présentée
  Et le statut passe à "Spec à valider"

Scénario: Spec sans jargon
  Quand la spec est présentée au créateur
  Alors elle ne contient ni Gherkin, ni nom de table, ni code

Scénario: Écran courant
  Étant donné un créateur sur l'écran "Liste des équipements"
  Quand il écrit "ajoute une colonne date de dernière maintenance"
  Alors l'Analyste identifie l'écran "Liste des équipements" comme écran modifié

Scénario: Donnée manquante
  Étant donné une demande qui nécessite une donnée absente du catalogue
  Alors l'Analyste l'explique au créateur
  Et la demande passe au statut "En attente équipe tech"

Scénario: Découpage
  Étant donné la demande "Gère toute la maintenance"
  Quand l'Analyste propose 3 demandes et que le créateur accepte
  Alors 2 issues sont créées au statut "À cadrer"
  Et le cadrage continue sur la première demande

Scénario: Reprise par un autre créateur
  Étant donné une demande "En cadrage" commencée par Marie
  Quand Paul ouvre la conversation et répond à la dernière question
  Alors l'Analyste poursuit en tenant compte de tout l'historique

Scénario: Pas d'écriture
  Quand l'Analyste traite une demande
  Alors aucun fichier du dépôt n'est modifié avant la validation de la spec
```

## 8. Hors périmètre

- Maquettes visuelles générées.
- Accès de l'Analyste aux données réelles (échantillons).
- Pièces jointes dans la demande.
