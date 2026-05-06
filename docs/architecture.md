# 🏗️ Architecture

Ce document présente l’architecture globale de MioAccounts.

---

## 🧭 Vue d’ensemble

MioAccounts est une application desktop reposant sur une architecture en couches :

- une interface utilisateur (frontend)
- un backend local
- une base de données embarquée

L’ensemble est encapsulé dans une application Electron.

---

## 🧩 Composants principaux

### ⚛️ Frontend (React + Vite)

Responsable de :

- l’interface utilisateur
- la gestion des interactions
- l’affichage des données (comptes, transactions, rapports)

Le frontend est structuré par fonctionnalités (feature-first), ce qui facilite la maintenabilité et l’évolution.

---

### 🔧 Backend (Node.js + Express)

Responsable de :

- la logique métier
- la validation des données
- l’accès à la base SQLite

Il agit comme une couche intermédiaire entre l’interface et les données.

---

### 💾 Base de données (SQLite)

Responsable de :

- la persistance des données
- le stockage dans un fichier `.mia`

Le choix d’une base embarquée permet un fonctionnement entièrement local.

---

### 🖥️ Desktop (Electron)

Responsable de :

- l’intégration frontend / backend
- l’accès au système de fichiers
- la distribution cross-platform

---

## 🔄 Flux de données

```text
Utilisateur
   ↓
Frontend (React)
   ↓
Backend (Express)
   ↓
SQLite (.mia)
```
