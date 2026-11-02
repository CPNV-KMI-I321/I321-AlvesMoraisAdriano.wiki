# Étape 00 - Squelette de notre API

## 1. Structure du projet

L'API est développée avec **Node.js et Express**, en utilisant les modules ES (`import` / `export`).

Le projet est organisé en plusieurs dossiers pour séparer les responsabilités :

```text
src/
├── controllers/
├── routes/
├── middlewares/
└── app.js
tests/
.env
.env.example
.gitignore
package.json
```

Dans `package.json`, la propriété suivante permet d'utiliser les modules ES :

```json
"type": "module"
```

## 2. Variables d'environnement

Les paramètres de configuration sont externalisés dans un fichier `.env` afin de pouvoir adapter l'API aux différents environnements.

Exemple de `.env.example` :

```env
PORT=3000
NODE_ENV=development
CORS_ORIGIN=*
```

Le fichier `.env` contient la configuration locale et n'est pas publié sur GitHub.

## 3. Configuration Git

Un fichier `.gitignore` permet d'exclure les dépendances, les configurations locales et les données sensibles.

```gitignore
node_modules/
.env
.idea/
```

Le dépôt contient deux branches :

- **main** : version stable respectant les critères du laboratoire.
- **develop** : branche de développement créée à partir de `main`.

## 4. Tests fonctionnels

### API accessible

Commande :

```bash
curl http://localhost:3000
```

Résultat attendu :

```json
{"message":"Welcome to the API"}
```

### Récupération des utilisateurs

Commande :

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

### Gestion des erreurs

Commande :

```bash
curl -i http://localhost:3000/users
```

Résultat attendu :

```text
HTTP/1.1 404 Not Found
```

Une ressource inexistante retourne correctement le code **404 Not Found**.

## 5. Conclusion

Le squelette de l'API est prêt lorsque la structure du projet est organisée, les variables d'environnement sont externalisées, les branches Git sont configurées et les trois tests fonctionnels sont validés.