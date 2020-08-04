# _Implémentation et robustesse_

## Gestion des erreurs

Une gestion d'encapsulation est présente.
Certains attributs sont public, d'autres privé avec présence de getters/setters.

La gestion d'exceptions est présente :

* [getCommand](https://github.com/melvinmajor/TaskList/blob/8325f856b0b8e1dfeb18ff6f5fa4844d045ee1d0/src/task/Main.java#L72-L74) est utilisé afin de parcourir la Map commands.
  Les Map ayant une gestion d'exception coïncidant avec celle nécessaire ici, aucune particularité de gestion d'exception n'a été ajoutée.
* La gestion d'exception liée à la méthode `equals(Object obj)` est présente dans [Task.java](https://github.com/melvinmajor/TaskList/blob/8325f856b0b8e1dfeb18ff6f5fa4844d045ee1d0/src/task/Task.java#L45-L61).
* La gestion d'exception liée à l'utilisation de la commande [exit](https://github.com/melvinmajor/TaskList/blob/8325f856b0b8e1dfeb18ff6f5fa4844d045ee1d0/src/task/Main.java#L41-L60) est présente.
  Ici, nous voyons que tant que l'utilisateur n'écrit pas la valeur `exit`, le programme analyse la commande inscrite, fait appel à `getCommand` et appelle la méthode `execute()` si elle existe, renvoie un message si elle n'existe pas.
* Les commandes présentes dans le package [commands](https://github.com/melvinmajor/TaskList/tree/cli/src/commands) ont une gestion d'exception en fonction des besoins :
  * `AddCommand` dispose d'une gestion d'exception au cas où la description entrée par l'utilisateur est vide,
  * `DeleteCommand` dispose d'une gestion d'exception au cas où l'ID entré par l'utilisateur n'est pas attribué, le programme attend l'appel d'une nouvelle commande en lieu et place d'un ID pour supprimer une tâche.
    Dans le cas où l'utilisateur n'entre aucun ID et appuie sur <kbd>Enter</kbd>, le programme attendra qu'il entre un ID.

Quelques spécifications de méthodes sont présentes afin de mieux comprendre le code et ainsi avoir une Javadoc plus claire.

## Tests unitaires

## Git

L'utilisation de GitHub s'est faite via le client Bash et l'utilisation des commandes correspondantes.
Ayant été par moment non présent chez moi et souhaitant avancer sur le projet, Git a été utilisé entre deux appareils différents.

L'utilisation de différentes branches afin de gagner en clarté et en structure a été suivie.
Les branches sont les suivantes :

* `master` : branche principale de GitHub, nous y retrouvons un code fonctionnel.
* `cli` : branche utilisée pour l'avancement de la programmation de l'interface console et de la base même du projet.
* `gui` : branche utilisée pour l'avancement de la programmation de l'interface graphique.
* `doc` : branche utilisée pour les différents documents, la Javadoc, etc.

De plus, le Wiki a également été mis à jour via le client Bash et non via l'interface web présente sur GitHub.
Cela a permis l'écriture plus aisée du Wiki ainsi que de profiter d'une visualisation en temps réel du rendu avant de réaliser un _"push"_.

## Propreté du code

Le code a été formaté afin d'être homogène.
De plus, il a été annoté à certains endroits lorsque jugé nécessaire afin d'en faciliter sa compréhension à la lecture.
