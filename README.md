# Exercice React : Liste de Tâches

Cet exercice est conçu pour vous aider à mettre en pratique vos connaissances de base de React, y compris la création de composants, l'utilisation de JSX, le passage de props, l'affichage de listes de données et l'application de styles avec les CSS Modules.

## Objectif

L'objectif est de créer une simple application de "Liste de Tâches" qui affiche une liste de tâches prédéfinies.

## Instructions

### Étape 1 : Créer le composant `Task`

1.  Dans le dossier `src`, créez un nouveau dossier nommé `components`.
2.  À l'intérieur de `src/components`, créez un nouveau fichier nommé `Task.jsx`.
3.  Dans `Task.jsx`, créez un composant fonctionnel nommé `Task`.
4.  Ce composant doit recevoir une prop nommée `task`. La prop `task` sera un objet avec les propriétés `id` et `title`.
5.  Le composant doit afficher le titre de la tâche dans un élément `<li>`.

### Étape 2 : Créer le composant `TaskList`

1.  Dans le dossier `src/components`, créez un nouveau fichier nommé `TaskList.jsx`.
2.  Dans `TaskList.jsx`, créez un composant fonctionnel nommé `TaskList`.
3.  Ce composant doit recevoir une prop nommée `tasks`. La prop `tasks` sera un tableau d'objets, où chaque objet représente une tâche.
4.  Le composant doit utiliser la méthode `.map()` pour itérer sur le tableau `tasks` et afficher un composant `Task` for chaque tâche.
5.  N'oubliez pas d'ajouter une `key` unique à chaque élément de la liste.

### Étape 3 : Styliser les composants avec les CSS Modules

1.  Créez un fichier `Task.module.css` dans le même dossier que le composant `Task`.
2.  Créez un fichier `TaskList.module.css` dans le même dossier que le composant `TaskList`.
3.  Ajoutez des styles à ces fichiers pour personnaliser l'apparence de votre liste de tâches. Par exemple, vous pouvez styliser la liste `<ul>`, les éléments `<li>`, etc.
4.  Importez les fichiers CSS dans leurs composants respectifs et utilisez les classes de style.

### Étape 4 : Intégrer les composants dans `App.jsx`

1.  Ouvrez le fichier `src/App.jsx`.
2.  Supprimez le contenu existant dans le `return` de la fonction `App`.
3.  Créez un tableau de tâches factices. Par exemple :

    ```javascript
    const tasks = [
      { id: 1, title: 'Apprendre React' },
      { id: 2, title: 'Créer des composants' },
      { id: 3, title: 'Utiliser les props' },
      { id: 4, title: 'Mapper des données' },
      { id: 5, title: 'Styliser avec les CSS Modules' },
    ];
    ```

4.  Importez le composant `TaskList`.
5.  Affichez un titre `<h1>` pour votre application (par exemple, "Ma Liste de Tâches").
6.  Affichez le composant `TaskList` en lui passant le tableau de tâches en tant que prop.

## Résultat Attendu

Lorsque vous lancez l'application, vous devriez voir le titre "Ma Liste de Tâches" suivi d'une liste non ordonnée des tâches que vous avez définies, avec les styles que vous avez appliqués.

Bonne chance !