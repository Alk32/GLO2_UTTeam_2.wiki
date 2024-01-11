**Note :** Ce guide a été écrit en considérant que toutes les fonctions fonctionnent comme prévu par les programmeurs. Même si il y a des erreurs et des bugs dans l’exécution du script, elles n’ont donc pas été prises en compte (le guide étant sensé être disponible une fois l’application déployée, et donc une fois les problèmes corrigés).

Ce guide vous illustrera les principales fonctions du logiciel, ainsi que comment les utiliser. Il faudra tout d’abord lancer le script HomeProjet.js, choisir votre statut (élève, professeur ou administrateur) et vous connecter avec un identifiant. Les différents statuts n’ont pas tous accès aux mêmes fonctionnalités. Les différences seront décrites dans la suite de ce guide. 

## 1. Vérifier la validité du format CRU

Entrez le chemin du fichier dont vous souhaitez connaître la validité. La console vous renvoie ensuite un message vous indiquant si votre fichier est bien dans un format CRU ou non. 

## 2. Consulter les salles disponibles selon le créneau horaire

Entrez le jour (L, MA, ME, J, V ou S) et l'heure (en format HH:MM-HH:MM) souhaité. La console affiche ensuite la liste des salles disponibles à cet horaire-là.

## 3. Consulter les disponibilités d’une salle

Entrez le nom de la salle dont vous voulez connaître les disponibilités. La console affiche ensuite tous les horaires à laquelle la salle choisie est disponible.

## 4. Consulter les informations d'une salle

Statut élève ou professeur : Entrez le nom de la salle dont vous voulez connaître les informations. La console affiche ensuite ses informations (Nombre de place, disponibilités, groupe de cours associé).

Statut administrateur : En choisissant cette fonctionnalité, la console affiche la liste de toutes les salles ainsi que leur taux d'occupation associé.

## 5. Gérer les réservations

**Statut élève et administrateur :** 
**5.1) Réserver une salle :** Entrez le jour, l'horaire et la salle que vous souhaitez réserver. La console renvoie ensuite un message de validation de la réservation, ou indique que la salle n'est pas disponible le cas échéant.  
**5.2) Voir vos réservations :** Cette fonctionnalité permet d'afficher toutes vos réservations.
**5.3) Annuler une réservation :** Entrez les caractéristiques de votre réservation. Si celles-ci sont correctes, votre réservation sera bien annulée. 

**Statut professeur :** 
**5.1) Réserver une salle :** Fonctionne de la même manière que pour un élève ou un administrateur, mais en tant que professeur, vous pouvez choisir de réserver une salle sur un créneau pour tout un semestre. Il vous faudra en plus pour cela préciser le nom de l'UE pour laquelle vous réservez la salle. 
**5.2) Voir vos réservations :** Fonctionne de la même manière que pour un élève ou un administrateur.
**5.3) Annuler une réservation :** Fonctionne de la même manière que pour un élève ou un administrateur.

## 6. Annuler une réservation

Cette fonctionnalité ne fonctionne pas. Pour annuler une réservation, voir 5.3

## 7. Visualiser l’occupation des salles

**Statut administrateur :** Entrez la salle dont vous souhaitez connaître l'occupation. La console affiche entre le taux d'occupation (en pourcentage) de la salle en question.

Cette fonctionnalité n'est pas disponible pour les élèves et les administrateurs.

## 8. Créer une salle

**Statut administrateur :** Pour créer une salle, il vous suffit de rentrer le nom de la salle que vous souhaitez créer. Un message vous est ensuite affiché pour confirmer la création de la salle. 

Cette fonctionnalité n'est pas disponible pour les élèves et les administrateurs.

## 9. Exporter un emploi du temps

**Statut administrateur :** Entrez le chemin souhaité pour enregistrer votre emploi du temps (ex: SujetA_data\edt1.cru). Entrez ensuite le chemin du fichier dans lequel vous voulez exporter (ex: Export). Votre emploi du temps est ensuite exporté. 

Cette fonctionnalité n'est pas disponible pour les élèves et les administrateurs.

## 10. Importer un emploi du temps

**Statut administrateur :** Entrez le nom du fichier a importer. Celui-ci est ensuite importé dans l'application. 

Cette fonctionnalité n'est pas disponible pour les élèves et les administrateurs.

## 11. Exporter au format CRU

**Statut administrateur :** Permet d'exporter les informations au format CRU.  

Cette fonctionnalité n'est pas disponible pour les élèves et les administrateurs.

## 12. Exit

Cette fonctionnalité permet d'arrêter l'exécution de l'application une fois terminé. 
