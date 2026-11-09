<html>
<body>
<!--StartFragment--><h2 data-pm-slice="1 3 []"><span>1. Objectif</span></h2><p><span>Compléter une API REST avec </span><strong><span>Node.js 24, Express et SQLite</span></strong><span> pour gérer les pizzas d'un foodtruck.</span></p><p><span>L'objectif est d'implémenter les opérations CRUD en respectant l'architecture du projet et les codes HTTP.</span></p><h2><span>2. Installation du projet</span></h2><p><span>Cloner le dépôt fourni par l'enseignant :</span></p><pre><code class="language-bash"><span>git clone https://github.com/CPNV-KMI-I321/I321-StarterCode-1.git
cd I321-StarterCode-1</span></code></pre><p><span>Installer les dépendances et démarrer le serveur :</span></p><pre><code class="language-bash"><span>npm ci
npm run dev</span></code></pre><p><span>L'API est accessible à l'adresse </span><code dir="ltr"><span>http://localhost:3000</span></code><span> et Swagger à </span><code dir="ltr"><span>http://localhost:3000/docs</span></code><span>.</span></p><h2><span>3. Structure du projet</span></h2><pre><code class="language-text"><span>src/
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
└── server.js</span></code></pre><ul data-spread="false"><li><p><strong><span>Routes :</span></strong><span> définissent les URL et méthodes HTTP.</span></p></li><li><p><strong><span>Controllers :</span></strong><span> gèrent les validations et réponses HTTP.</span></p></li><li><p><strong><span>Entities :</span></strong><span> exécutent les requêtes SQL.</span></p></li><li><p><strong><span>SQLite :</span></strong><span> stocke les pizzas.</span></p></li></ul><h2><span>4. Implémentation du CRUD</span></h2><h3><span>Étape 1 — Compléter l'entité Pizza</span></h3><p><span>Dans </span><code dir="ltr"><span>src/entities/Pizza.js</span></code><span>, compléter les méthodes suivantes :</span></p>
Méthode | SQL | Fonction
-- | -- | --
findById() | SELECT | Rechercher une pizza
create() | INSERT | Ajouter une pizza
update() | UPDATE | Modifier une pizza
remove() | DELETE | Supprimer une pizza

<p><span>Pour POST, retourner la pizza créée avec l'en-tête </span><code dir="ltr"><span>Location</span></code><span>.</span></p><p><span>Pour DELETE, retourner </span><code dir="ltr"><span>204 No Content</span></code><span>, sans corps de réponse.</span></p><h2><span>5. Validation des données</span></h2><p><span>Réutiliser les fonctions </span><code dir="ltr"><span>validateId()</span></code><span>, </span><code dir="ltr"><span>validatePizza()</span></code><span> et </span><code dir="ltr"><span>fail()</span></code><span> du fichier </span><code dir="ltr"><span>src/validation.js</span></code><span>.</span></p><ul data-spread="false"><li><p><strong><span>400 Bad Request :</span></strong><span> données ou identifiant invalides.</span></p></li><li><p><strong><span>404 Not Found :</span></strong><span> pizza inexistante.</span></p></li></ul><p><span>Exemple :</span></p><pre><code class="language-javascript"><span>// Vérification des données.
const data = validatePizza(req.body);

// Création de la pizza.
const pizza = Pizza.create(data);</span></code></pre><p><span>Exemple de données invalides :</span></p><pre><code class="language-json"><span>{
  "name": "",
  "price": -5
}</span></code></pre><p><span>Le serveur doit retourner une erreur HTTP </span><strong><span>400</span></strong><span>.</span></p><h2><span>6. Diagramme de l'architecture</span></h2><p><span>Créer le diagramme dans </span><code dir="ltr"><span>docs/a-completer.puml</span></code><span> :</span></p><pre><code class="language-plantuml"><span>@startuml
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
Controller --&gt; Route : Réponse
Route --&gt; Client : Réponse HTTP
@enduml</span></code></pre><p><span>Aucune requête SQL ne doit se trouver dans les routes ou les contrôleurs.</span></p><h2><span>7. Tests fonctionnels</span></h2><h3><span>Étape 1 — Démarrer le serveur</span></h3><pre><code class="language-bash"><span>npm run dev</span></code></pre><h3><span>Étape 2 — Tester avec Swagger</span></h3><p><span>Ouvrir </span><code dir="ltr"><span>http://localhost:3000/docs</span></code><span>.</span></p><p><span>Tester les opérations GET, POST, PUT et DELETE.</span></p><p><span>Exemple de pizza :</span></p><pre><code class="language-json"><span>{
  "name": "Margherita",
  "description": "Classique",
  "price": 14.5
}</span></code></pre><h3><span>Étape 3 — Lancer les tests automatisés</span></h3><pre><code class="language-bash"><span>npm test
npm run test:acceptance</span></code></pre><ul data-spread="false"><li><p><code dir="ltr"><span>npm test</span></code><span> vérifie les fonctionnalités initiales.</span></p></li><li><p><code dir="ltr"><span>npm run test:acceptance</span></code><span> vérifie le CRUD et les erreurs HTTP.</span></p></li></ul><h2><span>8. Validation du laboratoire</span></h2><ul data-spread="false"><li data-task-list-item="true" data-checked="false"><span class="task-list-item-checkbox" contenteditable="false"><input type="checkbox" tabindex="-1"></span><div class="task-list-item-content"><p><span>Méthodes CRUD implémentées.</span></p></div></li><li data-task-list-item="true" data-checked="false"><span class="task-list-item-checkbox" contenteditable="false"><input type="checkbox" tabindex="-1"></span><div class="task-list-item-content"><p><span>Requêtes SQL paramétrées.</span></p></div></li><li data-task-list-item="true" data-checked="false"><span class="task-list-item-checkbox" contenteditable="false"><input type="checkbox" tabindex="-1"></span><div class="task-list-item-content"><p><span>Contrôleurs fonctionnels.</span></p></div></li><li data-task-list-item="true" data-checked="false"><span class="task-list-item-checkbox" contenteditable="false"><input type="checkbox" tabindex="-1"></span><div class="task-list-item-content"><p><span>Validations utilisées.</span></p></div></li><li data-task-list-item="true" data-checked="false"><span class="task-list-item-checkbox" contenteditable="false"><input type="checkbox" tabindex="-1"></span><div class="task-list-item-content"><p><span>Erreurs HTTP 400 et 404 gérées.</span></p></div></li><li data-task-list-item="true" data-checked="false"><span class="task-list-item-checkbox" contenteditable="false"><input type="checkbox" tabindex="-1"></span><div class="task-list-item-content"><p><span>POST retourne 201 avec Location.</span></p></div></li><li data-task-list-item="true" data-checked="false"><span class="task-list-item-checkbox" contenteditable="false"><input type="checkbox" tabindex="-1"></span><div class="task-list-item-content"><p><span>DELETE retourne 204 sans contenu.</span></p></div></li><li data-task-list-item="true" data-checked="false"><span class="task-list-item-checkbox" contenteditable="false"><input type="checkbox" tabindex="-1"></span><div class="task-list-item-content"><p><span>Diagramme PlantUML réalisé.</span></p></div></li><li data-task-list-item="true" data-checked="false"><span class="task-list-item-checkbox" contenteditable="false"><input type="checkbox" tabindex="-1"></span><div class="task-list-item-content"><p><span>Tests automatisés réussis.</span></p></div></li><li data-task-list-item="true" data-checked="false"><span class="task-list-item-checkbox" contenteditable="false"><input type="checkbox" tabindex="-1"></span><div class="task-list-item-content"><p><span>Travail publié sur GitHub.</span></p></div></li></ul><!--EndFragment-->
</body>
</html>