# YourApp

> Plateforme permettant aux utilisateurs de créer leur propre application.

Ce document est la **source de vérité fonctionnelle** du projet. Il est construit
par itérations successives (questions / réponses) avant l'onboarding des agents
de développement. Chaque itération fait l'objet d'un commit.

## Statut

🟡 Phase de cadrage fonctionnel — aucune ligne de code produite.

## 1. Vision

YourApp est une **application qui s'auto-génère à partir des prompts de ses
utilisateurs**. L'utilisateur décrit en langage naturel ce dont il a besoin, et
l'application se construit / se modifie elle-même pour y répondre.

Le concept prolonge la **Factory d'agents Claude** déjà déployée chez un client :
aujourd'hui, faire évoluer une application demande de passer par Claude Code.
Demain, l'utilisateur métier formule sa demande **directement dans
l'application**, et un agent Claude (piloté via l'**API Claude**, sans Claude
Code) écrit le code, le teste et le livre.

> En résumé : **une Factory d'agents embarquée dans le produit**, pilotée par des
> utilisateurs non-techniques.

### Principe de répartition des rôles

| Qui | Fait quoi |
|-----|-----------|
| **Équipe technique (nous)** | Développe et maintient les **services backend** : connecteurs ERP et autres systèmes, logique métier réutilisable. |
| **Utilisateur métier** | **Compose** ces services par prompt pour créer son application (écrans, formulaires, tableaux de bord…). |
| **Agent IA (dans le produit)** | Traduit le prompt en **vrai code** (front et back) : assemble les services disponibles et écrit le code complémentaire nécessaire. |

## 2. Utilisateurs cibles

- **Profil principal : utilisateurs non-techniques (no-code).** Aucune notion de
  code attendue ; toute l'expérience doit être guidée.
- **Secteur : clients industriels.** Les applications servent des besoins métier
  de l'industrie et s'appuient sur les systèmes en place (ERP, etc.).

## 3. Fonctionnalités

### 3.1 Création d'application par prompt

- Mode de création principal : **prompt IA conversationnel**, directement depuis
  l'application.
- L'utilisateur itère sur son application par échanges successifs.
- **Périmètre de l'agent : code libre.** L'agent peut écrire du code arbitraire
  (front et back) en plus d'utiliser les services backend du catalogue.
- **Production : code généré puis déployé** (pas de moteur déclaratif
  interprété). Le code de l'application vit dans un dépôt Git.

### 3.2 Une application unique par client, qui évolue

- Chaque client possède **une seule application** qui grandit au fil des prompts
  (nouveaux modules, écrans, fonctionnalités).
- Il n'y a pas de catalogue de multiples applications par client.

### 3.3 Cycle de vie d'une modification

Chaque demande de l'utilisateur suit un flux de type Git :

1. L'utilisateur formule sa demande par prompt.
2. L'agent crée une **feature branch** et y développe la modification.
3. La modification est disponible en **brouillon / prévisualisation**.
4. L'utilisateur valide → **merge** sur la branche principale → **publication**.
5. L'historique des versions permet un retour arrière.

### 3.4 Types d'applications générées

- **Applications métier (CRUD)** : gestion de données, formulaires, listes,
  tableaux de bord.
- Alimentées par des **connecteurs** (ERP et autres systèmes) fournis par
  l'équipe technique.

## 4. Hors périmètre

_À définir._

## 5. Contraintes techniques & non fonctionnelles

### 5.1 Mode de développement

La plateforme sera développée par des **agents de développement IA** (type
Claude Code) à partir de ce README. Le document doit donc être suffisamment
précis pour servir de spécification exécutable.

## 6. Questions ouvertes

_À définir._

## Journal des itérations

| # | Date | Sujet |
|---|------|-------|
| 0 | 2026-12-03 | Initialisation du dépôt |
| 1 | 2026-12-03 | Vision, cible, mode de création, types d'apps |
| 2 | 2026-12-03 | Périmètre de l'agent, moteur, structure, cycle de publication |
