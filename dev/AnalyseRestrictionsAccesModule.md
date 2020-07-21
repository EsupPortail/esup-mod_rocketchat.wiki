# Analyse de la restriction d'accès au module dans moodle pour usage avec rocketchat
## Ce qui peut être restreint
* tout du moment qu'il y a un plugin
 * groupe
 * achèvement
 * date
 * profil
 * ...
### comment vérifier l'accessibilité d'un module pour un utilisateur donné
* utilisateur inscrit dans le cours
et
* `\core_availability\info_module::is_user_visible($rawmodule->id, $userid)`
* \core_availability\info_module ->is_available(&$information, $grabthelot = false, $userid = 0,\course_modinfo $modinfo = null)
  * -> obtain_dynamic_data
    * appelé à divers endroits de cm_info
      * get_user_visible -> private
      * is_visible_on_course_page -> public
      * get_available -> private
      * get_available_info -> private
      * obtain_view_data -> private
      * ...

il y en a donc partout et c'est ce qui contrôle l'accès à un module pour un utilisateur
* => on ne contrôle pas un accès RC suite à un evt d'inscription mais via un accès au module
* => pas évènement moodle
* => il va falloir implémenter une autre solution

### solutions pour propager les inscriptions aux groupes/rooms rocketchat
## task
* pour instance de moodule roccketchat
  * si dans un cours visible et est visible
  * si ses dates de sessions sont courantes
    * pour chaque personnes inscrites au cours
      * vérifier que le module est accessivle
        * si oui inscrire si nécessaire
        * si non desinscrire si nécessaire
## WIP



