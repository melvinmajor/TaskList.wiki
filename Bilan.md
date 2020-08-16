# _Bilan_

## Conclusion sur le résultat obtenu

Étant arrivé à une interface console et une interface graphique arrivant à fonctionner avec une base de code commune, respectant l'architecture MVC et accédant au même fichier centralisant les tâches enregistrées par l'utilisateur, on peut considérer le projet comme fonctionnel.

Malheureusement, il reste encore une zone d'ombre à corriger : le rafraichissement automatisé de l'interface graphique afin d'afficher les modifications apportées aux tâches (nouvelle tâche, suppression d'une tâche existante).
Ce problème n'est rencontré que sur Windows.
En effet, sur macOS et Linux, le rafraîchissement se fait bel et bien correctement.

De plus, avec un peu plus de temps, il aurait été possible d'ajouter des fonctionnalités complémentaires.

## Conclusion sur l'apprentissage

J'ai énormément appris de ce projet.
À la base, je ne voyais pas comment démarrer concrètement ce projet étant donné la difficulté de l'approche orientée-objet par rapport aux autres types de langages auquel j'ai eu l'habitude d'utiliser au fil de mes années d'études à l'EPHEC.

Ayant consacré mon travail de fin d'études principalement sur le langage de programmation `Python`, langage auquel je me suis formé courant de l'été passé afin de préparer au mieux le projet d'intégration où ce langage s'est avéré fort adéquat, j'ai remarqué une approche similaire entre `Python` et `Java`.

Néanmoins, la structure MVC et l'interface graphique m'ont posé plus de problèmes.
Je ne voyais pas comment rendre l'interface graphique indépendante de l'interface console tout en gardant le modèle MVC mis en place à l'écriture de l'interface console.
Avec un peu de recherche sur internet et quelques discussions avec un autre étudiant ainsi que deux amis dont l'un en master et l'un diplômé il y a peu, les pistes qui m'ont permis de me débloquer dans l'avancement de ce projet ont été trouvées.
Par ailleurs, je les remercie de m'avoir consacré un peu de leur temps afin de s'assurer que je comprenne bien certains concepts et de m'avoir poussé à expérimenter par moi-même pour trouver la solution adéquate.

## Points forts et pistes d'amélioration

### Pistes d'amélioration

_**Pistes d'amélioration globale :**_

* Ajout d'une date butoir à laquelle la tâche doit être remplie,
* Ajout d'un état "Done" ou "Not done",
* Tri en fonction de la date butoir ou de la date de création (actuellement uniquement sur base des ID correspondant à l'ordre de création),
* Possibilité de modifier la description, la date butoir et l'état d'une tâche sans obligatoirement la supprimer et la créer à nouveau.

_**Au niveau de l'interface console :**_

* Reconnaissance d'une lettre ou de la commande entière (a ou add, d ou delete, ls ou list),
* Possibilité d'inscrire directement la description de la tâche à ajouter à la suite de la commande add inscrite.

_**Au niveau de l'interface graphique :**_

* Rafraichissement automatisé de l'affichage des tâches sur Windows **(problème non rencontré sur macOS et Linux)**,
* Possibilité de choisir une tâche en cliquant dessus et en appuyant sur le bouton Delete, cela supprime la tâche directement,
* Amélioration de l'interface dans son ensemble afin de la rendre plus attrayante.

## Bonus

* Utilisation de Threads pour les deux interfaces,
* Développement réalisé sur base d'une réflexion typée à la méthodologie Scrum :
  * Début du développement le 20 juillet,
  * Interface console opérationnelle depuis le 26 juillet,
  * Interface graphique en mock-up depuis le 6 aout,
  * Interface graphique opérationnelle depuis le 15 aout.
* Présence d'une gestion avec message d'erreur lorsqu'on ajoute une tâche, mais qu'aucune valeur n'est entrée tant au niveau interface console que graphique,
* Interface console : en utilisant la commande delete, l'interface attend une valeur. Si aucune valeur n'est entrée et qu'on appuie sur <kbd>Enter</kbd>, l'interface ne réagit pas et attend un ID. Si une autre valeur est entrée qu'un chiffre, le programme comprendra qu'il faut quitter la commande.
