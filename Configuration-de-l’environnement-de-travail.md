# Configuration de l'environnement de travail

Cette page présente les logiciels nécessaires au développement dans le cadre du module I321. Elle explique leur installation et fournit les commandes permettant de vérifier leur bon fonctionnement.

## 1. Git SCM

Git est un système de gestion de versions permettant de suivre les modifications du code et de collaborer avec d'autres développeurs.

**Installation :** Télécharger Git depuis le [site officiel](https://git-scm.com/downloads), exécuter l'installateur et suivre les étapes proposées.

**Vérification :** Ouvrir un terminal et exécuter :

```bash
git --version
```

**Résultat :**
```text
git version 2.52.0.windows.1
```

Version minimale requise : 2.51.0.

## 2. WebStorm

WebStorm est un environnement de développement intégré (IDE) développé par JetBrains, principalement utilisé pour le développement JavaScript et TypeScript.

**Installation :** Télécharger WebStorm depuis le [site officiel](https://www.jetbrains.com/webstorm/download/), puis suivre les instructions de l'installateur.

**Vérification :** Ouvrir WebStorm et accéder à `Help > About` pour afficher la version installée.

**Résultat :** WebStorm version 2026.2.3.

Version minimale requise : 2025.2.

## 3. Node.js

Node.js est un environnement d'exécution permettant d'utiliser JavaScript en dehors d'un navigateur, notamment pour développer des applications côté serveur.

**Installation :** Télécharger une version compatible depuis le [site officiel](https://nodejs.org/), puis exécuter l'installateur.

**Vérification :** Exécuter la commande suivante :

```bash
node --version
```

**Résultat :**
```text
v25.8.0
```

Version minimale requise : 22.18.0.

## 4. NPM

NPM (Node Package Manager) est le gestionnaire de paquets utilisé avec Node.js. Il permet d'installer et de gérer les dépendances d'un projet JavaScript.

**Installation :** NPM est généralement installé automatiquement avec Node.js. Si nécessaire, il peut être mis à jour avec la commande :

```bash
npm install -g npm@11
```

**Vérification :** Exécuter :

```bash
npm --version
```

**Résultat :**
```text
11.20.0
```

Version minimale requise : 11.5.2.

## Conclusion

L'environnement de développement est correctement configuré lorsque les quatre logiciels sont installés et que leurs versions respectent les exigences du module I321.