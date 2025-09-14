# structureBackendNode

Ce projet est une API backend Node.js utilisant TypeScript, Express, Prisma et MySQL.

## Structure du projet

- `src/` : Contient le code source
  - `controllers/` : Contrôleurs Express
  - `middlewares/` : Middlewares personnalisés
  - `models/` : Modèles de données
  - `routes/` : Définition des routes
  - `services/` : Logique métier
  - `validators/` : Validation des données
  - `main.ts` : Point d'entrée principal
- `prisma/` : Fichiers de configuration Prisma
  - `schema.prisma` : Schéma de la base de données
- `.env` : Variables d'environnement (ex: connexion à la base de données)

## Prérequis

- Node.js >= 18
- MySQL (configuré selon `.env`)

## Installation

```bash
npm install
```

## Configuration

Modifiez le fichier `.env` pour adapter la connexion à votre base de données :

```
DATABASE_URL="mysql://root:monpassword@localhost:3307/ma_baseconf"
PORT=3000
```

## Commandes principales

- **Compiler le projet TypeScript** :
  ```bash
  npm run build
  ```
- **Lancer le serveur en production** :
  ```bash
  npm start
  ```
- **Lancer le serveur en développement (auto-reload)** :
  ```bash
  npm run node:dev
  ```
- **Générer le client Prisma** :
  ```bash
  npm run generate
  ```
- **Appliquer les migrations Prisma** :
  ```bash
  npm run migrate
  ```

## Démarrage rapide

1. Installez les dépendances :
   ```bash
   npm install
   ```
2. Compilez le projet :
   ```bash
   npm run build
   ```
3. Appliquez les migrations Prisma :
   ```bash
   npm run migrate
   ```
4. Lancez le serveur :
   ```bash
   npm start
   ```

## Notes
- Le projet utilise TypeScript, donc le code source est dans `src/` et compilé dans `dist/`.
- Les scripts du `package.json` facilitent le développement et le déploiement.
- Adaptez le schéma Prisma et la configuration MySQL selon vos besoins.

---

Pour toute question, consultez la documentation des dépendances ou ouvrez une issue.
