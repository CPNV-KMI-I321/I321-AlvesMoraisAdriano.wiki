## 1. Objectif

Créer le squelette d'une API REST avec Node.js et Express en respectant les bonnes pratiques de développement :

- Organisation du projet (routes, controllers, middlewares, tests).
- Externalisation des variables d'environnement.
- Configuration du dépôt Git et des branches.
- Vérification des routes et des codes HTTP.

## 2. Initialisation du projet

### Étape 1 — Installer les dépendances

Ouvrir un terminal dans le dossier du projet et exécuter :

```bash
npm init -y
npm install express cors dotenv
npm install --save-dev nodemon
```

Configurer `package.json` avec les propriétés suivantes :

```json
{
  "type": "module",
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js"
  }
}
```

Ajouter ces propriétés au fichier existant sans supprimer les dépendances générées par NPM.

### Étape 2 — Organiser les fichiers

Créer la structure suivante :

```text
src/
├── controllers/
│   └── usersController.js
├── routes/
│   └── usersRoutes.js
├── middlewares/
└── app.js
tests/
.env
.env.example
.gitignore
package.json
package-lock.json
```

Les routes définissent les URL et les contrôleurs contiennent la logique de traitement.

### Étape 3 — Configurer les variables d'environnement

Créer les fichiers `.env` et `.env.example` :

```env
PORT=3000
NODE_ENV=development
CORS_ORIGIN=*
```

Le fichier `.env` contient les valeurs locales et ne doit pas être publié sur GitHub. Le fichier `.env.example` sert de modèle.

La valeur `*` pour CORS convient à ce laboratoire, mais devra être limitée aux origines autorisées en production.

## 3. Développement de l'API

### Étape 4 — Créer le contrôleur

Fichier `src/controllers/usersController.js` :

```javascript
// Contrôleur retournant une liste fictive d'utilisateurs.
export const getUsers = (req, res) => {
    res.status(200).json([
        {
            id: 1,
            name: "Alice"
        }
    ]);
};
```

### Étape 5 — Créer la route

Fichier `src/routes/usersRoutes.js` :

```javascript
import { Router } from "express";
import { getUsers } from "../controllers/usersController.js";

// Création du routeur des utilisateurs.
const router = Router();

// GET /api/users
router.get("/", getUsers);

export default router;
```

### Étape 6 — Configurer le serveur

Fichier `src/app.js` :

```javascript
import express from "express";
import cors from "cors";
import "dotenv/config";

import usersRoutes from "./routes/usersRoutes.js";

// Initialisation de l'application Express.
const app = express();

// Configuration du port et des middlewares.
const PORT = process.env.PORT || 3000;

app.use(express.json());
app.use(cors({
    origin: process.env.CORS_ORIGIN || "*"
}));

// Route d'accueil.
app.get("/", (req, res) => {
    res.json({ message: "Welcome to the API" });
});

// Route des utilisateurs.
app.use("/api/users", usersRoutes);

// Gestion des routes inexistantes.
app.use((req, res) => {
    res.status(404).json({
        message: "Resource not found"
    });
});

// Démarrage du serveur.
app.listen(PORT, () => {
    console.log(`API démarrée sur le port ${PORT}`);
});
```

## 4. Configuration Git

### Étape 7 — Configurer `.gitignore`

Créer un fichier `.gitignore` :

```gitignore
node_modules/
.env
.idea/
coverage/
*.log
```

### Étape 8 — Configurer les branches

Après avoir créé le dépôt distant sur GitHub et configuré son adresse :

```bash
git init
git add .
git commit -m "Initialisation du squelette de l'API"
git branch -M main
git remote add origin URL_DU_DEPOT
git push -u origin main
```

Remplacer `URL_DU_DEPOT` par l'URL Git de son dépôt GitHub.

Créer ensuite la branche de développement :

```bash
git switch -c develop
git push -u origin develop
```

La branche `main` contient la version stable et `develop` sert aux développements suivants.

Si le dépôt local est déjà configuré, ne pas réinitialiser Git ni ajouter une seconde fois le remote `origin`.

## 5. Tests fonctionnels

### Étape 9 — Démarrer l'API

```bash
npm run dev
```

Le terminal doit afficher :

```text
API démarrée sur le port 3000
```

### Étape 10 — Vérifier les routes

Ouvrir un deuxième terminal pour tester les trois critères.

**Test 1 — API accessible**

```bash
curl http://localhost:3000
```

Résultat attendu :

```json
{"message":"Welcome to the API"}
```

**Test 2 — Récupération des utilisateurs**

```bash
curl http://localhost:3000/api/users
```

Résultat attendu :

```json
[
  {
    "id": 1,
    "name": "Alice"
  }
]
```

Code HTTP : **200 OK**

**Test 3 — Ressource inexistante**

```bash
curl -i http://localhost:3000/users
```

Résultat attendu :

```text
HTTP/1.1 404 Not Found
```

Le corps de la réponse contient :

```json
{"message":"Resource not found"}
```

Les trois tests doivent réussir pour valider le fonctionnement de l'API.

## 6. Validation du laboratoire

- [ ] Projet Node.js et Express initialisé.
- [ ] Modules ES configurés.
- [ ] Structure des dossiers organisée.
- [ ] Variables d'environnement externalisées.
- [ ] Fichier `.gitignore` configuré.
- [ ] Branches `main` et `develop` créées.
- [ ] Route `/` fonctionnelle.
- [ ] Route `/api/users` fonctionnelle.
- [ ] Erreur HTTP 404 correctement retournée.
- [ ] Code publié sur GitHub.

## 7. Sources

- [[Express Generator](https://expressjs.com/en/starter/generator.html)](https://expressjs.com/en/starter/generator.html)
- [[Documentation WebStorm](https://www.jetbrains.com/help/webstorm/developing-node-js-applications.html)](https://www.jetbrains.com/help/webstorm/developing-node-js-applications.html)
- [[Bonnes pratiques REST](https://restfulapi.net/resource-naming/)](https://restfulapi.net/resource-naming/)
- [[Variables d'environnement Node.js](https://nodejs.org/api/environment_variables.html)](https://nodejs.org/api/environment_variables.html)
- [[Code HTTP 404](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/404)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/404)