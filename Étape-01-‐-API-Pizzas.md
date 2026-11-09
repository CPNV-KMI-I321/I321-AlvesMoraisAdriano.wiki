<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span><span>Étape 01</span> - Foodtruck : CRUD des pizzas</span></h1><h2><span>1. Objectif</span></h2><p><span>Compléter une API REST avec </span><strong><span>Node.js 24, Express et SQLite</span></strong><span> pour gérer les pizzas d'un foodtruck.</span></p><p><span>L'objectif est d'implémenter les opérations CRUD en respectant l'architecture du projet et les codes HTTP.</span></p><h2><span>2. Installation du projet</span></h2><p><span>Cloner le dépôt fourni par l'enseignant :</span></p><pre><code><span>git clone https://github.com/CPNV-KMI-I321/I321-StarterCode-1.git
cd I321-StarterCode-1</span></code></pre><p><span>Installer les dépendances et démarrer le serveur :</span></p><pre><code><span>npm ci
npm run dev</span></code></pre><p><span>L'API est accessible sur </span><code><span>http://localhost:3000</span></code><span> et Swagger sur </span><code><span>http://localhost:3000/docs</span></code><span>.</span></p><h2><span>3. Structure du projet</span></h2><p><span>Le projet utilise une architecture en plusieurs couches :</span></p><pre><code><span>src/
├── config/
│   └── database.js
├── controllers/
│   └── pizzasController.js
├── entities/
│   └── Pizza.js
├── middleware/
│   └── errorHandler.js
├── routes/
│   └── pizzas.js
├── validation.js
├── app.js
└── server.js</span></code></pre><ul><li><p><strong><span>Routes :</span></strong><span> définissent les URL et les méthodes HTTP.</span></p></li><li><p><strong><span>Controllers :</span></strong><span> vérifient les données et gèrent les réponses HTTP.</span></p></li><li><p><strong><span>Entities :</span></strong><span> exécutent les requêtes SQL.</span></p></li><li><p><strong><span>SQLite :</span></strong><span> stocke les pizzas.</span></p></li></ul><h2><span>4. Implémentation du CRUD</span></h2><h3><span>Étape 1 — Compléter l'entité Pizza</span></h3><p><span>Dans </span><code><span>src/entities/Pizza.js</span></code><span>, compléter les méthodes suivantes :</span></p>
Méthode | Requête SQL | Fonction
-- | -- | --
findById() | SELECT | Rechercher une pizza
create() | INSERT | Ajouter une pizza
update() | UPDATE | Modifier une pizza
remove() | DELETE | Supprimer une pizza

<p><span>Pour POST, retourner la pizza créée avec l'en-tête </span><code><span>Location</span></code><span>.</span></p><p><span>Pour DELETE, retourner </span><code><span>204 No Content</span></code><span>, sans corps de réponse.</span></p><h2><span>5. Validation des données</span></h2><p><span>Les fonctions </span><code><span>validateId()</span></code><span>, </span><code><span>validatePizza()</span></code><span> et </span><code><span>fail()</span></code><span> sont déjà fournies dans </span><code><span>src/validation.js</span></code><span>.</span></p><p><span>Elles permettent de gérer les erreurs :</span></p><ul><li><p><strong><span>400 Bad Request :</span></strong><span> identifiant ou données invalides.</span></p></li><li><p><strong><span>404 Not Found :</span></strong><span> pizza inexistante.</span></p></li></ul><p><span>Exemple de validation dans un contrôleur :</span></p><pre><code><span>// Vérification des données reçues.
const data = validatePizza(req.body);

// Création uniquement si les données sont valides.
const pizza = Pizza.create(data);</span></code></pre><p><span>Exemple de données invalides :</span></p><pre><code><span>{
  "name": "",
  "price": -5
}</span></code></pre><p><span>Le serveur doit retourner une erreur HTTP </span><strong><span>400</span></strong><span>.</span></p><h2><span>6. Diagramme de l'architecture</span></h2><p><span>Le diagramme est réalisé dans </span><code><span>docs/a-completer.puml</span></code><span>.</span></p><pre><code><span>@startuml
actor Client
participant "Route Express" as Route
participant "Controller" as Controller
participant "Entity Pizza" as Entity
database SQLite

Client -&gt; Route : Requête HTTP
Route -&gt; Controller : Appel de la fonction
Controller -&gt; Entity : Appel de la méthode
Entity -&gt; SQLite : Requête SQL paramétrée
SQLite --&gt; Entity : Résultat
Entity --&gt; Controller : Données
Controller --&gt; Client : Réponse HTTP
@enduml</span></code></pre><p><span>Cette architecture permet de séparer les responsabilités. Aucune requête SQL ne doit être présente dans les routes ou les contrôleurs.</span></p><h2><span>7. Tests fonctionnels</span></h2><h3><span>Étape 1 — Démarrer le serveur</span></h3><pre><code><span>npm run dev</span></code></pre><h3><span>Étape 2 — Tester avec Swagger</span></h3><p><span>Ouvrir </span><code><span>http://localhost:3000/docs</span></code><span>.</span></p><p><span>Vérifier les opérations GET, POST, PUT et DELETE.</span></p><p><span>Exemple de pizza à créer :</span></p><pre><code><span>{
  "name": "Margherita",
  "description": "Classique",
  "price": 14.5
}</span></code></pre><h3><span>Étape 3 — Exécuter les tests automatisés</span></h3><pre><code><span>npm test
npm run test:acceptance</span></code></pre><ul><li><p><code><span>npm test</span></code><span> vérifie les fonctionnalités initiales.</span></p></li><li><p><code><span>npm run test:acceptance</span></code><span> vérifie les nouvelles fonctionnalités CRUD et les erreurs HTTP.</span></p></li></ul><p><span>Les tests d'acceptation doivent réussir sans modifier leurs assertions.</span></p><h2><span>8. Validation du laboratoire</span></h2><ul><li><span><input></span><div><p><span>Méthodes SQL CRUD implémentées.</span></p></div></li><li><span><input></span><div><p><span>Requêtes SQL paramétrées.</span></p></div></li><li><span><input></span><div><p><span>Contrôleurs fonctionnels.</span></p></div></li><li><span><input></span><div><p><span>Validations </span><code><span>validateId()</span></code><span> et </span><code><span>validatePizza()</span></code><span> utilisées.</span></p></div></li><li><span><input></span><div><p><span>Erreurs HTTP 400 et 404 correctement retournées.</span></p></div></li><li><span><input></span><div><p><span>POST retourne 201 avec l'en-tête Location.</span></p></div></li><li><span><input></span><div><p><span>DELETE retourne 204 sans contenu.</span></p></div></li><li><span><input></span><div><p><span>Diagramme PlantUML réalisé.</span></p></div></li><li><span><input></span><div><p><span>Tests automatisés réussis.</span></p></div></li><li><span><input></span><div><p><span>Travail publié sur GitHub.</span></p></div></li></ul><h2><span>9. Conclusion</span></h2><p><span>Cette étape permet de compléter une API REST en implémentant les opérations CRUD sur les pizzas.</span></p><p><span>L'architecture sépare les routes, les contrôleurs et les entités afin de faciliter la maintenance du code.</span></p><p><span>Les données sont stockées dans SQLite et leur validité est vérifiée avant chaque création ou modification.</span></p><h2><span>Sources</span></h2><ul><li><p><a href="https://github.com/CPNV-KMI-I321/I321-StarterCode-1"><span>Dépôt du Starter 1</span></a></p></li><li><p><a href="https://expressjs.com/"><span>Documentation Express</span></a></p></li><li><p><a href="https://nodejs.org/api/sqlite.html"><span>Documentation SQLite de Node.js</span></a></p></li></ul></body></html><!--EndFragment-->
</body>
</html># Étape 01 - Foodtruck : CRUD des pizzas

## 1. Objectif

Compléter une API REST avec **Node.js 24, Express et SQLite** pour gérer les pizzas d'un foodtruck.

L'objectif est d'implémenter les opérations CRUD en respectant l'architecture du projet et les codes HTTP.

## 2. Installation du projet

Cloner le dépôt fourni par l'enseignant :

```bash
git clone https://github.com/CPNV-KMI-I321/I321-StarterCode-1.git
cd I321-StarterCode-1
```

Installer les dépendances et démarrer le serveur :

```bash
npm ci
npm run dev
```

L'API est accessible sur `http://localhost:3000` et Swagger sur `http://localhost:3000/docs`.

## 3. Structure du projet

Le projet utilise une architecture en plusieurs couches :

```text
src/
├── config/
│   └── database.js
├── controllers/
│   └── pizzasController.js
├── entities/
│   └── Pizza.js
├── middleware/
│   └── errorHandler.js
├── routes/
│   └── pizzas.js
├── validation.js
├── app.js
└── server.js
```

- **Routes :** définissent les URL et les méthodes HTTP.
- **Controllers :** vérifient les données et gèrent les réponses HTTP.
- **Entities :** exécutent les requêtes SQL.
- **SQLite :** stocke les pizzas.

## 4. Implémentation du CRUD

### Étape 1 — Compléter l'entité Pizza

Dans `src/entities/Pizza.js`, compléter les méthodes suivantes :

| Méthode | Requête SQL | Fonction |
|---|---|---|
| `findById()` | SELECT | Rechercher une pizza |
| `create()` | INSERT | Ajouter une pizza |
| `update()` | UPDATE | Modifier une pizza |
| `remove()` | DELETE | Supprimer une pizza |

Les requêtes SQL utilisent des paramètres `?` pour éviter les injections SQL.

Exemple :

```javascript
const pizza = db.prepare(
    "SELECT * FROM pizzas WHERE id = ?"
).get(id);
```

### Étape 2 — Compléter les contrôleurs

Dans `src/controllers/pizzasController.js`, compléter les fonctions `get`, `create`, `update` et `remove`.

Les contrôleurs appellent les méthodes de l'entité et retournent les codes HTTP appropriés.

| Méthode HTTP | Route | Code attendu |
|---|---|---|
| GET | `/api/pizzas` | 200 |
| GET | `/api/pizzas/:id` | 200 |
| POST | `/api/pizzas` | 201 |
| PUT | `/api/pizzas/:id` | 200 |
| DELETE | `/api/pizzas/:id` | 204 |

Pour POST, retourner la pizza créée avec l'en-tête `Location`.

Pour DELETE, retourner `204 No Content`, sans corps de réponse.

## 5. Validation des données

Les fonctions `validateId()`, `validatePizza()` et `fail()` sont déjà fournies dans `src/validation.js`.

Elles permettent de gérer les erreurs :

- **400 Bad Request :** identifiant ou données invalides.
- **404 Not Found :** pizza inexistante.

Exemple de validation dans un contrôleur :

```javascript
// Vérification des données reçues.
const data = validatePizza(req.body);

// Création uniquement si les données sont valides.
const pizza = Pizza.create(data);
```

Exemple de données invalides :

```json
{
  "name": "",
  "price": -5
}
```

Le serveur doit retourner une erreur HTTP **400**.

## 6. Diagramme de l'architecture

Le diagramme est réalisé dans `docs/a-completer.puml`.

```plantuml
@startuml
actor Client
participant "Route Express" as Route
participant "Controller" as Controller
participant "Entity Pizza" as Entity
database SQLite

Client -> Route : Requête HTTP
Route -> Controller : Appel de la fonction
Controller -> Entity : Appel de la méthode
Entity -> SQLite : Requête SQL paramétrée
SQLite --> Entity : Résultat
Entity --> Controller : Données
Controller --> Client : Réponse HTTP
@enduml
```

Cette architecture permet de séparer les responsabilités. Aucune requête SQL ne doit être présente dans les routes ou les contrôleurs.

## 7. Tests fonctionnels

### Étape 1 — Démarrer le serveur

```bash
npm run dev
```

### Étape 2 — Tester avec Swagger

Ouvrir `http://localhost:3000/docs`.

Vérifier les opérations GET, POST, PUT et DELETE.

Exemple de pizza à créer :

```json
{
  "name": "Margherita",
  "description": "Classique",
  "price": 14.5
}
```

### Étape 3 — Exécuter les tests automatisés

```bash
npm test
npm run test:acceptance
```

- `npm test` vérifie les fonctionnalités initiales.
- `npm run test:acceptance` vérifie les nouvelles fonctionnalités CRUD et les erreurs HTTP.

Les tests d'acceptation doivent réussir sans modifier leurs assertions.

## 8. Validation du laboratoire

- [ ] Méthodes SQL CRUD implémentées.
- [ ] Requêtes SQL paramétrées.
- [ ] Contrôleurs fonctionnels.
- [ ] Validations `validateId()` et `validatePizza()` utilisées.
- [ ] Erreurs HTTP 400 et 404 correctement retournées.
- [ ] POST retourne 201 avec l'en-tête Location.
- [ ] DELETE retourne 204 sans contenu.
- [ ] Diagramme PlantUML réalisé.
- [ ] Tests automatisés réussis.
- [ ] Travail publié sur GitHub.

## 9. Conclusion

Cette étape permet de compléter une API REST en implémentant les opérations CRUD sur les pizzas.

L'architecture sépare les routes, les contrôleurs et les entités afin de faciliter la maintenance du code.

Les données sont stockées dans SQLite et leur validité est vérifiée avant chaque création ou modification.

## Sources

- [[Dépôt du Starter 1](https://github.com/CPNV-KMI-I321/I321-StarterCode-1)](https://github.com/CPNV-KMI-I321/I321-StarterCode-1)
- [[Documentation Express](https://expressjs.com/)](https://expressjs.com/)
- [[Documentation SQLite de Node.js](https://nodejs.org/api/sqlite.html)](https://nodejs.org/api/sqlite.html)