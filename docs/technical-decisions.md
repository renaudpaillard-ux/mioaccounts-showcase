# ⚙️ Décisions techniques clés

Ce document présente les principaux choix techniques réalisés dans le cadre du développement de MioAccounts, ainsi que les compromis associés.

---

## 🧠 Modèle comptable en double entrée (transactions + splits)

### Choix

Le modèle de données repose sur une logique de **double entrée**, inspirée des outils de gestion financière avancés comme KMyMoney.

Chaque transaction est composée de plusieurs lignes (“splits”) permettant de ventiler un montant entre différents comptes ou catégories.

### Pourquoi

- garantir la cohérence comptable
- permettre des cas d’usage avancés (répartition, transferts, ajustements)
- offrir une base extensible pour des fonctionnalités futures
- faciliter l’import/export avec des outils existants (ex : KMyMoney)

### Compromis

- complexité plus élevée que des modèles simplifiés
- UX plus exigeante à concevoir

---

## 💾 Stockage local et format de fichier (.mia)

### Choix

Les données sont stockées dans un fichier SQLite local (`.mia`), qui encapsule l’ensemble des informations de l’utilisateur.

### Pourquoi

- simplicité de déploiement (aucun serveur requis)
- portabilité du fichier (copie / sauvegarde facile)
- indépendance vis-à-vis d’un service externe
- transparence (format SQLite standard)
- performance adaptée à un usage desktop

### Compromis

- absence de multi-utilisateur temps réel
- gestion des sauvegardes à la charge de l’utilisateur
- absence de chiffrement natif du fichier
- sécurité reposant sur les mécanismes du système (chiffrement disque, etc.)

---

## 🖥️ Application desktop avec Electron

### Choix

L’application est construite avec Electron afin de proposer une expérience desktop cross-platform.

### Pourquoi

- mutualisation des compétences web (React, Node.js)
- développement rapide
- distribution simplifiée (macOS / Linux)
- accès au système de fichiers local

### Compromis

- consommation mémoire plus élevée qu’une app native
- dépendance à Chromium

---

## ⚛️ Frontend React + Vite

### Choix

Utilisation de React avec Vite pour le frontend.

### Pourquoi

- écosystème mature
- structuration en composants
- excellente expérience de développement avec Vite
- rapidité de build

### Compromis

- nécessité de structurer correctement pour éviter la complexité
- gestion de l’état à maîtriser

---

## 🔧 Backend Node.js + Express

### Choix

Backend local basé sur Node.js et Express.

### Pourquoi

- simplicité d’implémentation
- cohérence avec l’écosystème JavaScript
- séparation claire des responsabilités (frontend / backend)

### Compromis

- nécessite une structuration rigoureuse pour rester maintenable
- pas forcément nécessaire pour des apps très simples

---

## 🔒 Approche “local-first”

### Choix

Aucune dépendance à un service cloud.

### Pourquoi

- confidentialité des données financières
- fonctionnement hors ligne
- contrôle total par l’utilisateur

### Compromis

- pas de synchronisation multi-appareils
- sécurité dépendante du système local

---

## 🤖 Utilisation de l’IA comme assistant de développement

### Choix

Utilisation d’outils d’IA (ChatGPT, Claude) pour assister le développement.

### Pourquoi

- accélération du développement
- exploration de solutions techniques
- aide au débogage

### Compromis

- nécessité de validation systématique
- importance de garder la maîtrise des décisions
