## Héritage

Je n'ai hérité que des composants swing tel que JFrame ou JPanel afin de faciliter la création de fenêtre et l'utilisation des composants Swing.

## Interface

N'utilisant pas de pattern "Observable" avec mon MVC, j'ai choisit d’implémenter des interfaces ActionListener. Cela me permet de créer une communication entre les Contrôleur, Vues et Modèles.