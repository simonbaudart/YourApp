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
au lieu d'agents qui produisent du code pour des développeurs, ce sont les
utilisateurs métier qui pilotent la génération directement depuis l'application.

### Principe de répartition des rôles

| Qui | Fait quoi |
|-----|-----------|
| **Équipe technique (nous)** | Développe et maintient les **services backend** : connecteurs ERP et autres systèmes, logique métier réutilisable. |
| **Utilisateur métier** | **Compose** ces services par prompt pour créer son application (écrans, formulaires, tableaux de bord…). |
| **IA (dans le produit)** | Traduit le prompt en application en assemblant les services disponibles. |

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

### 3.2 Types d'applications générées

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
