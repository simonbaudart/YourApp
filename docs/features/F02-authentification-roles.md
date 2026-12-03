# F02 — Authentification & rôles

| Champ | Valeur |
|-------|--------|
| Statut | ✅ Spécifiée |
| Dépend de | F01 |
| Utilisée par | F05, F09, F10, F11 et toute fonctionnalité générée |

## 1. Objectif

Authentifier les utilisateurs de l'application via le **SSO Entra ID du
client** et déterminer leurs droits (créateur, utilisateur, accès restreints à
certains écrans) à partir de **groupes de sécurité Entra ID**.

## 2. Décisions

| Sujet | Décision |
|-------|----------|
| Enregistrement de l'application | **App registration single-tenant dans le tenant Entra ID du client** (créée par l'admin du client, ou par nous avec ses droits, à l'onboarding — F04). |
| Accès à l'application | Réservé aux membres d'un **groupe « Utilisateurs »** dédié. |
| Rôle créateur | Membres d'un **groupe « Créateurs »** dédié. |
| Droits fins | Un créateur **peut demander qu'un module / écran soit réservé à un ou plusieurs groupes Entra existants** ; l'agent implémente la restriction. |
| Previews | Servies **en sous-chemin d'un domaine unique** (ex. `https://preview.<app>/<id-feature>/`) : une seule redirect URI à enregistrer pour toutes les previews. Objectif : **limiter le nombre de déploiements** et la configuration Entra (voir F09). |

## 3. Configuration

Dans `app.config.yml` (renseigné à l'onboarding, F04) :

| Clé | Contenu |
|-----|---------|
| `auth.tenantId` | Tenant Entra ID du client |
| `auth.clientId` | Identifiant de l'app registration |
| `auth.groups.users` | Object ID du groupe « Utilisateurs » |
| `auth.groups.creators` | Object ID du groupe « Créateurs » |

Les secrets éventuels (secret client, certificat) ne sont pas dans le dépôt
mais dans la configuration de l'hébergement.

## 4. User stories

- **US-02.1** — En tant qu'employé du client membre du groupe Utilisateurs, je
  me connecte avec mon compte Microsoft professionnel et j'accède à
  l'application publiée.
- **US-02.2** — En tant qu'employé non membre des groupes autorisés, je suis
  refusé avec un message clair m'indiquant qui contacter.
- **US-02.3** — En tant que membre du groupe Créateurs, je vois en plus le
  panneau chat et le sélecteur d'environnement.
- **US-02.4** — En tant que créateur, je peux demander « cet écran n'est visible
  que par le groupe Maintenance » et l'agent applique cette restriction.
- **US-02.5** — En tant que créateur, je navigue de la production vers une
  preview sans me reconnecter.

## 5. Règles de gestion

- **RG-02.1** — Un utilisateur doit appartenir au groupe Utilisateurs **ou** au
  groupe Créateurs pour accéder à l'application. Un créateur a implicitement
  le rôle utilisateur.
- **RG-02.2** — Le contrôle des droits est fait **côté API** (le front ne fait
  que masquer) : tout endpoint d'un écran restreint vérifie l'appartenance au
  groupe.
- **RG-02.3** — Les restrictions par groupe sont **déclaratives et
  centralisées** (une politique d'autorisation par restriction, définie dans
  le code selon une convention documentée dans `docs/conventions/`), pour être
  lisibles par le reviewer.
- **RG-02.4** — L'agent ne peut référencer que des **groupes Entra existants** ;
  il ne crée pas de groupe. Si le groupe demandé est introuvable, il le
  signale au créateur lors du cadrage.
- **RG-02.5** — L'app registration ne remonte que les **groupes assignés à
  l'application**, pour éviter la limite du nombre de groupes dans le jeton.
  Tout groupe utilisé dans une restriction doit donc être assigné à l'app
  (action de l'admin du client, signalée par l'agent).
- **RG-02.6** — Les environnements de preview utilisent la **même app
  registration** que la production ; la session SSO est partagée entre
  production et previews.
- **RG-02.7** — L'application doit fonctionner sous un **chemin de base
  configurable** (`basePath` Next.js, fixé au build : racine en production,
  `/<id-demande>/` en preview).

## 6. Critères d'acceptation

```gherkin
Scénario: Accès autorisé
  Étant donné un utilisateur membre du groupe "Utilisateurs"
  Quand il ouvre l'application
  Alors il est authentifié via Entra ID et voit l'application sans le panneau chat

Scénario: Accès refusé
  Étant donné un utilisateur du tenant membre d'aucun groupe autorisé
  Quand il ouvre l'application
  Alors il voit une page "accès refusé" lui indiquant de contacter son administrateur

Scénario: Rôle créateur
  Étant donné un utilisateur membre du groupe "Créateurs"
  Quand il ouvre l'application
  Alors il voit le panneau chat et le sélecteur d'environnement

Scénario: Écran restreint à un groupe
  Étant donné un écran réservé au groupe "Maintenance"
  Et un utilisateur qui n'en est pas membre
  Quand il appelle l'API de cet écran
  Alors il reçoit une réponse 403
  Et l'écran n'apparaît pas dans son menu

Scénario: Navigation vers une preview
  Étant donné un créateur connecté en production
  Quand il bascule vers la preview "/f123/"
  Alors il accède à la preview sans nouvelle saisie d'identifiants
```

## 7. Hors périmètre

- Comptes locaux, invités externes (B2B), utilisateurs hors tenant.
- Création ou gestion de groupes Entra depuis l'application.
- Écran d'administration des rôles dans l'application.
- Accès de l'équipe tech Wavenet à l'application (elle travaille via GitHub).
