Ce guide développeur est adressé aux équipes de maintenance du projet GLO2_UTTeam. Il permet de donner une vision d’ensemble de la structure du projet et de la conduite à adopter vis-à-vis de sa maintenance. 


1. Cadrage projet


JavaScript : 
Cet utilitaire est développé selon les codes du langage JavaScript, il sera donc indispensable de maîtriser ce langage pour participer à ce projet GLO2_UTTeam.


Format de données : 
* iCalendar, permettant de partager des données de calendrier
* CRU (*.cru), permettant d’associer une salle à un cours, un créneau d’enseignement, un type de cours, un nombre de place, un horaire, un index de sous-groupe


Format JavaScript Object Notation (*.json) : 
Il s’agit d’un format textuel qui permet l’échange de données. Les fichiers de ce type permettent d’échanger facilement des données grâce à un parser et de configurer un projet. Il est donc important de vérifier et d’alimenter ces formats JSON pour être au courant des différentes avancées du projet. 


Format documentation (*.txt) : 
La documentation permet de simplifier la compréhension du code et de la structure générale du projet, celle-ci est donc à maintenir et compléter de façon claire et concise régulièrement.


2. Soutenabilité du projet 
Il est important de veiller à la soutenabilité du projet sur le long terme notamment en faisant attention à mettre à jour toutes les dépendances JavaScript utilisées (par exemple dans Node.js). 




3. Maintenir
Il est nécessaire de tester régulièrement les différents composants de l'utilitaire pour vérifier leur état, corriger les bugs ou assurer de la dernière version des dépendances utilisées. Ces tests unitaires devront respecter les normes du langage JavaScript et participer à l’amélioration du projet selon les retours des utilisateurs. Ainsi il est important de maintenir à jour un cahier de recette avec de nombreux scénarios pour assurer de la qualités de chacune des fonctionnalités de l’utilitaire et pour répondre au mieux aux besoins utilisateurs.