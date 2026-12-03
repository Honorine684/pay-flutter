# Pay

Application mobile Flutter de portefeuille : inscription, cartes bancaires virtuelles et envoi d'argent, avec stockage local SQLite.

![Aperçu de Pay](docs/screenshot.png)

## Fonctionnalités

- Inscription et connexion avec validation de l'e-mail et du mot de passe, session conservée sur l'appareil
- Création de cartes virtuelles : numéro et CVV générés aléatoirement, enregistrés en base locale
- Portefeuille : affichage des cartes et graphique d'activité (fl_chart)
- Envoi d'argent : choix de la carte et du destinataire, validation des champs
- Navigation par barre inférieure animée

## Stack technique

- Flutter et Dart
- sqflite (base de données SQLite locale)
- shared_preferences (session utilisateur)
- fl_chart, u_credit_card, flutter_snake_navigationbar

## Installation

Prérequis : Flutter (Dart 3.6 ou plus).

```bash
git clone https://github.com/Honorine684/pay-flutter.git
cd pay-flutter/pay
flutter pub get
flutter run
```

## Contexte

Projet de formation réalisé en une semaine (février 2025). Les données restent sur le téléphone : il n'y a pas de backend.
