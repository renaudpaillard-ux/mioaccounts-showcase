<p align="center">
    <img src="assets/logo/mioaccounts-logo.png" alt="MioAccounts" width="120">
</p>

<h1 align="center">MioAccounts</h1>

<p align="center">
  Application desktop de gestion financière personnelle basée sur un moteur comptable en double entrée et un stockage local portable.
</p>

<p align="center">
  <img alt="macOS" src="https://img.shields.io/badge/macOS-supported-lightgrey">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-supported-lightgrey">
  <img alt="Electron" src="https://img.shields.io/badge/Electron-desktop-blue">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-.mia-blue">
  <img alt="License" src="https://img.shields.io/badge/license-proprietary-red">
</p>

---

MioAccounts est une application desktop locale permettant de gérer ses finances personnelles de manière fiable et structurée.  
Inspirée d’outils comme KMyMoney, elle repose sur un modèle comptable en double entrée (transactions + ventilations) et utilise un format de fichier portable `.mia` basé sur SQLite.

L’ensemble des données est stocké localement, sans dépendance à un service distant, garantissant un contrôle total sur ses informations financières.

---

## 🎬 Démonstration

### Création d’une transaction avec ventilation (splits)

![Demo](assets/demo/mioaccounts-transaction-split.gif)

### Navigation dans l’application

![Navigation](assets/demo/mioaccounts-general.gif)

---

## 🎯 Objectif

Ce projet a été conçu avec une approche pragmatique :

- proposer une application **simple à utiliser**
- garantir un **stockage local et pérenne des données**
- s’appuyer sur des concepts comptables solides (double entrée)
- offrir une **expérience desktop fluide et cohérente**

---

## ✨ Fonctionnalités principales

- Gestion de plusieurs comptes
- Suivi des transactions avec ventilations (splits)
- Catégories hiérarchiques
- Bénéficiaires et méthodes de paiement
- Transactions récurrentes
- Rapprochement bancaire
- Rapports et tableau de bord
- Import / Export de fichiers KMyMoney

---

## 🖥️ Captures

> Aperçu de l’application en conditions réelles d’utilisation.

### Accueil

![Accueil](assets/screenshots/mioaccounts-home.png)

### Transactions

![Transactions](assets/screenshots/mioaccounts-transactions.png)

### Édition d’une transaction (ventilation)

![Édition transaction](assets/screenshots/mioaccounts-transaction-split.png)

### Portefeuille

![Portefeuille](assets/screenshots/mioaccounts-portfolio.png)

---

## 📦 Installation

Les binaires sont disponibles via GitHub Releases :  
👉 https://github.com/renaudpaillard-ux/mioaccounts-showcase/releases

Voir aussi [releases.md](releases.md) pour les détails de distribution.

Formats disponibles :

- macOS : `.dmg`
- Linux : `.AppImage`
- Linux : `.deb`

---

## 🧪 Environnements testés

MioAccounts a été testé sur les environnements suivants :

- macOS Tahoe 26.4.1 (Intel x64)
- Ubuntu 24.04
- Linux Mint 22.1

Les binaires fournis sont destinés à ces plateformes et devraient fonctionner sur des systèmes proches, sans garantie exhaustive.

---

## 💾 Format de fichier `.mia`

MioAccounts repose sur un format de fichier simple et portable :

- fichier SQLite local (`.mia`)
- aucune dépendance à un service cloud
- données entièrement contrôlées par l’utilisateur

⚠️ À noter :

- les données ne sont pas chiffrées par l’application
- la sécurité repose sur les mécanismes du système (chiffrement disque, contrôle d’accès, etc.)

---

## 🧠 Approche technique

L’application repose sur une architecture moderne et modulaire :

- **Frontend** : React + Vite
- **Backend** : Node.js + Express
- **Base de données** : SQLite (better-sqlite3)
- **Desktop** : Electron
- **Environnement de développement** : Visual Studio Code

Le modèle de données s’appuie sur une logique de **double entrée (transactions + splits)**, permettant une représentation fiable et extensible des opérations financières.

---

## 🏗️ Architecture

Une vue d’ensemble de l’architecture de l’application est disponible ici :  
👉 [docs/architecture.md](docs/architecture.md)

---

## ⚙️ Décisions techniques

Les principaux choix de conception et leurs compromis sont détaillés ici :  
👉 [docs/technical-decisions.md](docs/technical-decisions.md)

---

## 🤖 Utilisation de l’IA

Ce projet a été développé avec l’appui d’outils d’intelligence artificielle, notamment ChatGPT (Codex) et Claude Code, dans une démarche d’apprentissage et d’amélioration des pratiques de développement.

L’IA a été utilisée comme un **assistant de développement** pour :

- explorer des pistes d’architecture
- accélérer certaines phases d’implémentation
- aider au débogage et à la résolution de problèmes
- améliorer la qualité du code et de la documentation

Les choix techniques, la conception globale et les arbitrages restent entièrement pilotés et validés manuellement.

Cette approche s’inscrit dans une logique moderne de développement où l’IA est utilisée comme **outil d’augmentation**, et non comme substitut au raisonnement du développeur.

---

## 📄 Licence

Ce projet est présenté à des fins de démonstration uniquement.  
Le code source de MioAccounts n’est pas public et reste propriétaire.
