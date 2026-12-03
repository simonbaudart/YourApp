# F04 — Onboarding d'un client

| Champ | Valeur |
|-------|--------|
| Statut | ✅ Spécifiée |
| Dépend de | F01, F02, F03 |
| Utilisée par | Toutes les features à l'exécution |

## 1. Objectif

Permettre à l'équipe tech de mettre en service l'application d'un nouveau
client, de la VM vierge jusqu'à une application **accessible, authentifiée et
capable de traiter une première demande**, en suivant une **procédure
manuelle documentée**.

## 2. Décisions

| Sujet | Décision |
|-------|----------|
| Automatisation (MVP) | **Procédure manuelle documentée** (checklist pas à pas, commandes à copier). Pas de script ni de portail. |
| Machine | **Le client fournit une VM.** Nous y installons Docker, le reverse proxy et le runner GitHub auto-hébergé. |
| Base de l'application | **SQL Server en conteneur sur la VM.** |
| Réseau / DNS / TLS | **Réseau interne du client** uniquement ; noms DNS internes et **certificat émis par l'autorité interne du client**. |
| Sauvegardes | **Assurées par nous** : sauvegarde planifiée de la base et copie hors de la VM. |
| Supervision | **Aucune en MVP** : le pilote remonte les incidents. |

## 3. Livrable

Un document `docs/onboarding.md` **dans le template** (donc présent dans chaque
dépôt client), structuré en étapes cochables.

## 4. Étapes de la procédure

### 4.1 Prérequis à obtenir du client

| # | Élément | Fourni par |
|---|---------|------------|
| 1 | VM Linux accessible par nous (SSH), dimensionnement minimal documenté | Client |
| 2 | Sortie Internet de la VM vers GitHub et l'API Claude (HTTPS sortant) | Client |
| 3 | Deux noms DNS internes : production (ex. `app.client.local`) et previews (ex. `preview.app.client.local`) | Client |
| 4 | Certificat(s) TLS émis par l'autorité interne pour ces deux noms | Client |
| 5 | App registration Entra ID dans le tenant du client, avec les redirect URIs production et preview (F02) | Admin Entra du client (ou nous avec ses droits) |
| 6 | Groupes Entra « Utilisateurs » et « Créateurs », assignés à l'app | Admin Entra du client |
| 7 | Compte SQL en lecture seule sur la base source + liste des vues autorisées (F03) | DBA du client |
| 8 | Clé API Claude de la souscription Anthropic du client | Client |
| 9 | Langues actives (FR / NL / EN) | Client |

### 4.2 Côté GitHub

1. Créer le dépôt du client à partir du template.
2. Renseigner `app.config.yml` : langues actives, tenant, client ID, groupes
   (F02), base de chemin des previews.
3. Créer les secrets GitHub Actions : clé API Claude, token GitHub de
   l'application (F06).
4. Configurer la protection de la branche principale et `CODEOWNERS`
   (`src/server/services/`, `.github/`, catalogue → équipe tech).
5. Enregistrer le runner auto-hébergé de la VM sur le dépôt.

### 4.3 Côté VM

1. Installer Docker et Docker Compose.
2. Installer et enregistrer le **runner GitHub auto-hébergé**.
3. Déployer le **reverse proxy** : `app.client.local` → production,
   `preview.app.client.local/<id-demande>/` → conteneur de preview (F09),
   avec les certificats internes.
4. Démarrer le **conteneur SQL Server** de l'application (volume persistant).
5. Configurer les secrets d'hébergement : chaîne de connexion de la base de
   l'app, chaîne de connexion en lecture seule de la base source,
   configuration Entra ID, clé API Claude (agent Analyste embarqué), token
   GitHub de l'application.
6. Mettre en place la **sauvegarde** (voir 5).

### 4.4 Catalogue et premier déploiement

1. Rédiger le catalogue des vues autorisées (F03) et le committer.
2. Lancer le premier déploiement de production depuis la branche principale.

### 4.5 Recette d'onboarding

Dérouler les critères d'acceptation (section 7) et les cocher dans le
document.

## 5. Sauvegardes

- **RG-04.1** — Sauvegarde complète de la base de l'application **chaque
  nuit**, par un job planifié sur la VM.
- **RG-04.2** — Les sauvegardes sont **copiées hors de la VM** vers un
  emplacement géré par nous (destination à définir — voir 8).
- **RG-04.3** — Rétention par défaut : 30 jours (à valider avec le client).
- **RG-04.4** — Une **restauration de test** est réalisée lors de
  l'onboarding.

## 6. User stories

- **US-04.1** — En tant qu'équipe tech, je suis une checklist unique pour
  mettre en service un client sans oublier d'étape.
- **US-04.2** — En tant qu'équipe tech, je sais dès le départ quoi demander au
  client (prérequis), pour ne pas bloquer l'installation.
- **US-04.3** — En tant que client, mes données restent sur mon réseau interne
  et ma base applicative est sauvegardée.

## 7. Critères d'acceptation (recette d'onboarding)

```gherkin
Scénario: Accès à l'application
  Étant donné un membre du groupe "Utilisateurs" sur le réseau du client
  Quand il ouvre https://app.client.local
  Alors il est authentifié via Entra ID et voit l'application avec un certificat valide

Scénario: Lecture de la base source
  Quand le module de démonstration lit une vue du catalogue
  Alors les données de la base client s'affichent

Scénario: Chaîne de demande opérationnelle
  Étant donné un membre du groupe "Créateurs"
  Quand il formule une première demande dans le chat
  Alors le workflow Cadrage démarre sur le runner auto-hébergé
  Et l'agent répond dans le chat

Scénario: Preview opérationnelle
  Quand une branche de test est déployée en preview
  Alors elle est accessible sur https://preview.app.client.local/<id-demande>/

Scénario: Sauvegarde et restauration
  Étant donné la sauvegarde de la nuit
  Quand on la restaure dans une base de test
  Alors la restauration réussit
```

## 8. Points ouverts

- Destination de la copie hors site des sauvegardes (stockage Wavenet, stockage
  du client ?), compte tenu de l'hébergement en réseau interne.
- Dimensionnement minimal de la VM (CPU, RAM, disque), dépendant du nombre de
  previews simultanées (F09).

## 9. Hors périmètre

- Script ou portail d'onboarding automatisé.
- Supervision / alerting de la production.
- Exposition sur Internet, certificats publics.
- Hébergement fourni par Wavenet.
