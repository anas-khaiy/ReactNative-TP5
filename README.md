# TechMarket App

Une application mobile React Native Expo qui affiche un catalogue de produits technologiques.

## Fonctionnalités

- Affichage d'une liste de produits avec FlatList pour des performances optimales
- Composants réutilisables (ProductItem)
- Styles séparés avec StyleSheet
- Interface utilisateur moderne et responsive

## Installation

1. Installer les dépendances :
```bash
npm install
```

2. Lancer l'application :
```bash
npm start
```

3. Scanner le QR code avec l'application Expo Go sur votre appareil iOS

## Structure du projet

```
techmarket-app/
├── components/
│   └── ProductList.js    # Composant principal avec FlatList
├── App.js                # Point d'entrée de l'application
├── package.json          # Dépendances du projet
└── app.json             # Configuration Expo
```

## Technologies utilisées

- React Native
- Expo
- FlatList pour l'affichage de listes performantes
- StyleSheet pour la gestion des styles
