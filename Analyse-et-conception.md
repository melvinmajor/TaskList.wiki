# _Analyse et conception_

## Description du sujet

Ce projet est une forme de liste de tâches.
L'intérêt ici est de pouvoir l'utiliser quotidiennement pour diverses tâches provenant de divers domaines : les cours, les projets personnels/professionnels, etc.

Comme requis, ce programme fonctionnera sous l'architecture MVC (Model-View-Controller).
Une interface en ligne de commandes est prévue et est l'interface principale.
Une interface graphique sera également développée (sous Swing ou JavaFX).

Le langage de programmation Java est utilisé et d'après les prérequis, sa version 12 est la version recommandée.
Étant donné qu'il s'agit d'une version non "LTS" (Long-Term-Support) et le support de Java SE 12 étant arrêté depuis septembre 2019, le Java Development Kit (JDK) utilisé pour le développement du projet sera sous la version 14 dont le support est maintenu jusqu'en septembre 2020.

Plus d'information sur le support des versions de Java à l'adresse suivante : <https://www.oracle.com/java/technologies/java-se-support-roadmap.html>.

### But du projet

Proposer une application simple d'utilisation permettant de créer une nouvelle tâche ainsi que de la supprimer lorsque terminée ou nécessaire.
En d'autres termes, les tâches entrées doivent être stockées et l'utilisateur doit pouvoir y accéder ainsi que de les gérer.

## Cahier des charges

### Besoins fonctionnels

* En tant qu'utilisateur, je veux... :
  * Ajouter une tâche en indiquant une description quelconque,
  * Voir toutes les tâches enregistrées **afin de** parcourir toutes mes tâches en cours,
  * Supprimer une tâche de façon rapide **afin de** supprimer les tâches terminées,
  * Avoir une aide dans l'interface console **afin de** connaître toutes les commandes disponibles et ce qu'elles font,
  * Disposer d'une interface graphique simple et intuitive.

_Quelques idées d'implémentations futures / pistes d'amélioration intéressantes :_

* En tant qu'utilisateur, je veux... :
  * Éventuellement, enregistrer une date butoir pour ma tâche **afin de** mieux gérer les priorités,
  * Voir toutes les tâches triées en fonction de la date butoir (celles sans date seraient en tête de liste).

### Contraintes

L'application Java doit répondre à certaines exigences générales :

* Exploite de manière adéquate les concepts orientés-objet,
* Présente une interface graphique,
* Respecte l’architecture MVC,
* Comporte au moins une Collection ou une Map utilisée à bon escient,
* Comporte au moins un héritage utilisé à bon escient,
* Comporte au moins une interface utilisée à bon escient.

De plus, il devra répondre à quelques exigences propres au projet :

* Le stockage des tâches est nécessaire pour permettre à l'utilisateur de retrouver ces tâches après avoir quitté l'application,
* Un système d'ID doit être implémenté afin de faciliter la suppression d'une tâche.

## Diagramme de classe UML

![Diagramme de classe UML du projet TaskList](https://github.com/melvinmajor/TaskList/raw/master/src/UML.png)

Le programme est structuré en différents packages :

* [commands](https://github.com/melvinmajor/TaskList/tree/master/src/commands) : dispose d'une interface principale auquel toutes les classes en dépendent. C'est ici qu'on retrouve toutes les commandes dont l'utilisateur à accès (hormis `exit` étant un appel système),
* [storage](https://github.com/melvinmajor/TaskList/tree/master/src/storage) : toute la gestion d'enregistrement des tâches s'y retrouve. Ainsi, malgré la fermeture de l'application en vue console ou graphique, au prochain démarrage, les données utilisateurs ne sont pas perdues puisque stocké physiquement et localement,
* [task](https://github.com/melvinmajor/TaskList/tree/master/src/task) : l'interface console (fichier [Main.java](https://github.com/melvinmajor/TaskList/blob/master/src/task/Main.java)) ainsi que la structure d'une tâche et la façon dont elle s'affiche y sont présent,
* [gui](https://github.com/melvinmajor/TaskList/tree/master/src/gui) : un package spécifiquement dédié à l'interface graphique. Cette interface tient en une seule classe mais elle pourrait être scindée afin de gagner un peu au niveau clarté. Par soucis d'efficacité au niveau du temps de développement, ce découpage en plusieurs petits fichiers n'a pas été réalisé.

L'explication par rapport à l'architecture MVC est expliqué plus bas.

## Concepts Orienté-Objets

Java est un langage de programmation orienté objet.
En d'autres termes, il s'articule autour d'objets et de données plutôt que d'actions et de logique, ce qui signifie que les objets à manipuler sont plus importants que la logique à utiliser pour effectuer les manipulations.

Dans ce projet, une interface principale [Command.java](https://github.com/melvinmajor/TaskList/blob/master/src/commands/Command.java) est présente.
Elle propose une structure pour toutes les commandes inclus dans ce même package [commands](https://github.com/melvinmajor/TaskList/tree/master/src/commands) proposant ainsi une description, ce qu'il exécute et une explication sur son usage.

## Architecture MVC

> La structure du pattern MVC (Model-View-Controller) est faite de la manière suivante :
>
> * Un modèle (Model) contient les données à afficher.
> * Une vue (View) contient la présentation de l'interface graphique.
> * Un contrôleur (Controller) contient la logique concernant les actions effectuées par l'utilisateur.

Dans ce projet, nous assimilons :

* Le modèle comme étant le fichier contenant la liste de tâches, fichier étant généré par [Memory.java](https://github.com/melvinmajor/TaskList/blob/master/src/storage/Memory.java) présent dans le package [storage](https://github.com/melvinmajor/TaskList/tree/master/src/storage).
Les éléments des tâches sont récupérés via [Task.java](https://github.com/melvinmajor/TaskList/blob/master/src/task/Task.java).
* Concernant les vues :
  * L'interface console _(= CLI)_, présent dans le package [task](https://github.com/melvinmajor/TaskList/tree/master/src/task), directement dans [Main.java](https://github.com/melvinmajor/TaskList/blob/master/src/task/Main.java),
  * L'interface graphique _(= GUI)_, présent dans le package [gui](https://github.com/melvinmajor/TaskList/tree/master/src/gui), directement dans [Screen.java](https://github.com/melvinmajor/TaskList/blob/master/src/gui/Screen.java).
* Le contrôleur étant représenté par les commandes dans le package [commands](https://github.com/melvinmajor/TaskList/tree/master/src/commands) qui est muni d'une interface et des différentes commandes que l'utilisateur peut utiliser.

Des héritages sont présent concernant [AddCommandGui](https://github.com/melvinmajor/TaskList/blob/master/src/commands/AddCommandGui.java) dépendant de [AddCommand](https://github.com/melvinmajor/TaskList/blob/master/src/commands/AddCommand.java), de même pour [DeleteCommandGui](https://github.com/melvinmajor/TaskList/blob/master/src/commands/DeleteCommandGui.java) dépendant de [DeleteCommand](https://github.com/melvinmajor/TaskList/blob/master/src/commands/DeleteCommand.java).
Les versions `Gui` de ces derniers disposent d'une méthode `execute()` modifiée étant donné qu'il est attendu d'avoir l'affichage de messages graphique plutôt que console.

## Collection

Une Map est utilisée pour lister les différentes commandes disponibles pour l'utilisateur.
Cette Map, nommée **commands**, permet de comparer la commande entrée par l'utilisateur et si elle correspond à une commande disponible, le contrôleur correspondant est alors appelé.

De plus, une List est utilisée pour faciliter l'affichage et la gestion des tâches présents dans le fichier généré par [Memory.java](https://github.com/melvinmajor/TaskList/blob/master/src/storage/Memory.java)

```java
private static Map<String, Command> commands = new HashMap<>();
public static List<Task> tasks = new ArrayList<>();
```

[Code snippet - Main.java](https://github.com/melvinmajor/TaskList/blob/master/src/task/Main.java#L20-L22)

## Interface graphique

> Si besoin, les images sont disponible dans le dossier [doc](https://github.com/melvinmajor/TaskList/tree/master/doc) du repository.

| Vue principale | Ajout d'une tâche | Ajout d'une tâche vide affichant un message | Suppression d'une tâche |
|----------------|-------------------|---------------------------------------------|-------------------------|
| ![TaskList GUI v1.0 on Windows - Main](https://github.com/melvinmajor/TaskList/raw/master/doc/GUI-v1.0win-Main.png) | ![TaskList GUI v1.0 on Windows - Add a task](https://github.com/melvinmajor/TaskList/raw/master/doc/GUI-v1.0win-Add.png) | ![TaskList GUI v1.0 on Windows - Error message when the new task has an empty string](https://github.com/melvinmajor/TaskList/raw/master/doc/GUI-v1.0win-AddError.png) | ![TaskList GUI v1.0 on Windows - Delete](https://github.com/melvinmajor/TaskList/raw/master/doc/GUI-v1.0win-Delete.png) |
| ![TaskList GUI v1.0 on macOS - Main](https://github.com/melvinmajor/TaskList/raw/master/doc/GUI-v1.0macOS-Main.png) | ![TaskList GUI v1.0 on macOS - Add a task](https://github.com/melvinmajor/TaskList/raw/master/doc/GUI-v1.0macOS-Add.png) | ![TaskList GUI v1.0 on macOS - Error message when the new task has an empty string](https://github.com/melvinmajor/TaskList/raw/master/doc/GUI-v1.0macOS-AddError.png) | ![TaskList GUI v1.0 on macOS - Delete](https://github.com/melvinmajor/TaskList/raw/master/doc/GUI-v1.0macOS-Delete.png) |

![TaskList CLI + GUI v1.0 - Same data on both views](https://github.com/melvinmajor/TaskList/raw/master/doc/CLI%2BGUI-v1.0.png)

## Interface console

![TaskList CLI v1.0 - Complete test on CLI](https://github.com/melvinmajor/TaskList/raw/master/doc/CLI-v1.0.png)
