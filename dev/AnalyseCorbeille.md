# Analyse problème de la corbeille
## Poblématique
* Comment prendre en charge le fonctionnement avec corbeil
* La corbeille a en effet un comportement très spécial :
  * elle fait une sauvegarde du module sous forme de fichier puis supprime celui çi
  * si restauration elle fait une restauration du module à partir du fichier précédent avec un nouvel id de module
  * le soucis se situe donc ici
    * au passage en corbeille l'id du module est perdu et l'évènement de suppression du module est déclenché
    * à la restauration c'est nouveau module qui est créé sans aucun moyen - identifié- de récupérer les données de l'ancien
## Analyse

## Solution 1
:warning: en cours d'analyse
* archiver le group Rocket.Chat associé au module
  * :warning: trouver un moyen d'identifier le passage en corbeille s'il a eu lieu
  * ajout de données en bdd?
* inclure des données moodle dans les goupes Rocket.Chat avec /api/v1/groups.setCustomFields
* laisser une cron faire le ménage sur Rocket.Chat en cherchant si le module est définitivement supprimé
  * On peut même mettre le cron sur moodle en listant tous les canaux de la plateforme RC et en comparant ceux qui sont en corbeille avec ceux ayant un customField indiquant une mise en corbeille, pour s'assurer de la cohérence.
