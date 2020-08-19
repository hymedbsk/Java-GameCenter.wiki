# Les concepts Orienté-object

Chaque classe a été réfléchis pour respecter la base même de l'orienté object : 

* Tout appartient à une classe sauf les variables de types primitives
* Pour accéder à une classe il faut en déclarer une instance de classe ou objet
* Une classe est composée de sa déclaration, de variables et des définitions de ses méthodes.

Afin d'appuyer ces concepts vus durant mon apprentissage j'ai utilisé des _**Interfaces**_ et _**l'héritage**_.

## Héritage

Je n'ai hérité que des composants swing tel que JFrame ou JPanel afin de faciliter la création de fenêtre et l'utilisation des composants Swing.

## Interface

N'utilisant pas de pattern "Observable" avec mon MVC, j'ai choisit d’implémenter des interfaces ActionListener. Cela me permet de créer une communication entre les Contrôleur, Vues et Modèles.