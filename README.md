# 🏆 Plateforme de gestion de tournois

> Projet réalisé en 2025 à **Supinfo Paris**

## 📋 Description

API REST complète développée en Symfony permettant de gérer des tournois sportifs : création de tournois, gestion des joueurs, inscriptions, matchs et scores. Inclut une interface d'administration et un système de notifications.

## 🎯 Fonctionnalités

- 🏟️ Création et gestion de tournois (dates, lieu, sport, participants max)
- 👥 Gestion des joueurs et inscriptions
- ⚽ Gestion des matchs et scores
- 🔔 Notifications automatiques (victoire, mise à jour des scores)
- 🛡️ Interface d'administration sécurisée (accès admin uniquement)
- 🔐 Authentification et gestion des rôles
- ⚡ Statut des matchs mis à jour automatiquement

## 🛠️ Technologies utilisées

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Symfony](https://img.shields.io/badge/Symfony-000000?style=flat&logo=symfony&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)

## 📂 Structure du projet

```
tournament-platform/
├── src/
│   ├── Controller/
│   │   ├── TournamentController.php
│   │   ├── PlayerController.php
│   │   ├── RegistrationController.php
│   │   └── SportMatchController.php
│   ├── Entity/
│   │   ├── Tournament.php
│   │   ├── User.php
│   │   ├── Registration.php
│   │   └── SportMatch.php
│   └── EventListener/
│       └── NotificationListener.php
├── migrations/
├── fixtures/
└── README.md
```

## 🔗 Routes principales

| Méthode | Route | Description |
|---|---|---|
| GET | `/api/tournaments` | Liste des tournois |
| POST | `/api/tournaments` | Créer un tournoi |
| GET | `/api/players` | Liste des joueurs |
| POST | `/register` | Créer un compte |
| POST | `/api/tournaments/{id}/registrations` | S'inscrire à un tournoi |
| GET | `/api/tournaments/{id}/sport-matchs` | Matchs d'un tournoi |

## 🚀 Installation

```bash
git clone https://github.com/alaamine/tournament-platform
cd tournament-platform
composer install
cp .env .env.local  # Configurer la BDD
php bin/console doctrine:migrations:migrate
php bin/console doctrine:fixtures:load
symfony serve
```

## 🔍 Ce que j'ai appris

- Développement d'une API REST avec Symfony
- Respect des normes RESTful
- Gestion des entités et relations avec Doctrine ORM
- Système d'authentification et gestion des rôles
- Tests unitaires et fixtures
- Événements et notifications automatiques

---

*Projet académique — Supinfo Paris 2025*
