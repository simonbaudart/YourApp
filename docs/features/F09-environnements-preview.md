# F09 — Environnements de preview

| Champ | Valeur |
|-------|--------|
| Statut | ✅ Spécifiée |
| Dépend de | F02, F04, F08 |
| Utilisée par | F10, F11 |

## 1. Objectif

Donner à chaque demande en cours un **environnement de preview** où les
créateurs testent la modification **sur les données réelles**, sans risque
pour la production, avant de la publier.

## 2. Décisions

| Sujet | Décision |
|-------|----------|
| Hébergement | Un **conteneur par demande** sur la **VM du client**, à côté de la production. |
| URL | **Sous-chemin d'un domaine de preview unique** : `https://preview.<app>/<id>/` (F02). |
| Base de données | **Même instance SQL Server que la production** : lecture des tables de production, écriture **uniquement dans le schéma `d<id>`** de la demande. |
| Base source du client | Lecture seule, comme en production (F03). |
| Nombre de previews | **Illimité** : une preview tourne tant que la demande est ouverte. La VM est dimensionnée en conséquence (F04). |
| Réinitialisation des données | **Bouton « Réinitialiser les données »** dans le chat. |
| Accès | **Créateurs uniquement**. |

## 3. Cycle de vie

| Événement | Effet |
|-----------|-------|
| Fin de la Réalisation (F08) | Construction de l'image (`basePath=/<id>/`), création / mise à jour du schéma `d<id>`, démarrage ou remplacement du conteneur, ajout de la route au reverse proxy. |
| Affinage (F10) | Nouvelle Réalisation → la preview est **remplacée** ; les données du schéma `d<id>` sont **conservées** (sauf migration qui recrée une table). |
| « Réinitialiser les données » | Le schéma `d<id>` est **recréé** et ses tables recopiées depuis les tables de production courantes. |
| Publication (F11) | La preview est **supprimée** après le déploiement en production ; le schéma `d<id>` est conservé (il devient celui de la version provisoire en production). |
| Abandon | Conteneur, route et schéma `d<id>` **supprimés** (workflow `cleanup.yml`, F06). |

## 4. Règles de gestion

- **RG-09.1** — Chaque preview se connecte à SQL Server avec un **compte SQL
  propre à la demande** : `SELECT` sur les schémas de production, tous droits
  sur le seul schéma `d<id>`, aucun droit ailleurs. Le compte est créé au
  premier déploiement et supprimé avec le schéma.
- **RG-09.2** — Une preview contient **uniquement la branche de sa demande**
  (basée sur la branche principale) ; elle n'inclut pas les autres demandes en
  cours.
- **RG-09.3** — L'accès est réservé au groupe **Créateurs** : tout autre
  utilisateur reçoit une page « accès réservé aux créateurs ».
- **RG-09.4** — Une **bannière permanente** en haut de la preview indique
  « Preview — demande #<id> : <titre> » et que les données saisies ne sont pas
  en production.
- **RG-09.5** — Le **bypass d'authentification** pour les E2E est actif sur les
  previews uniquement (F08).
- **RG-09.6** — Le reverse proxy route `preview.<app>/<id>/` vers le conteneur
  de la demande ; une demande sans preview active renvoie une page « preview
  indisponible » avec le statut de la demande.
- **RG-09.7** — « Réinitialiser les données » est disponible pour tout créateur
  (F10), demande une confirmation et n'est possible que hors run en cours.
- **RG-09.8** — Les conteneurs de preview ont des **limites de ressources**
  (CPU, mémoire) pour ne pas dégrader la production.

## 5. User stories

- **US-09.1** — En tant que créateur, je teste la nouvelle fonctionnalité avec
  les vraies données de l'entreprise, sans risquer de les abîmer.
- **US-09.2** — En tant que créateur, je sais toujours si je suis en preview ou
  en production.
- **US-09.3** — En tant que créateur, je remets les données de test à zéro pour
  refaire un essai propre.
- **US-09.4** — En tant qu'utilisateur non créateur, je ne peux pas accéder aux
  previews.

## 6. Critères d'acceptation

```gherkin
Scénario: Déploiement d'une preview
  Étant donné la demande 123 dont la Réalisation se termine
  Alors la preview est accessible sur https://preview.<app>/123/
  Et une bannière indique "Preview — demande #123"

Scénario: Isolation des écritures
  Étant donné la preview de la demande 123
  Quand un créateur crée un enregistrement
  Alors il est écrit dans le schéma "d123"
  Et aucune table de production n'est modifiée

Scénario: Tentative d'écriture hors schéma
  Quand le code de la preview 123 tente d'écrire dans une table de production
  Alors SQL Server refuse l'opération

Scénario: Réinitialisation
  Étant donné des données de test saisies dans la preview 123
  Quand un créateur clique sur "Réinitialiser les données" et confirme
  Alors le schéma "d123" est recréé à partir des données de production actuelles

Scénario: Accès refusé
  Étant donné un membre du groupe "Utilisateurs" qui n'est pas créateur
  Quand il ouvre https://preview.<app>/123/
  Alors il voit "accès réservé aux créateurs"

Scénario: Abandon
  Quand la demande 123 est abandonnée
  Alors le conteneur, la route, le compte SQL et le schéma "d123" sont supprimés
```

## 7. Hors périmètre

- Mise en veille / plafond de previews.
- Partage de preview à des utilisateurs non créateurs.
- Preview combinant plusieurs demandes.
