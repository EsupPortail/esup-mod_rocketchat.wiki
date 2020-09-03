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
* on doit passer par le code moodle car chaque plugin available a sa stratégie d'accès incluse dans son code
* hors l'accès RC doit pouvoir se contrôler hors moodle
* => il va falloir implémenter une autre solution

### solutions pour propager les inscriptions aux groupes rocketchat
## Tâche de recherche de restriction de modules
* pour instance de moodule roccketchat
  * si dans un cours visible et est visible
  * si ses dates de sessions sont courantes
    * pour chaque personnes inscrites au cours
      * vérifier que le module est accessible
        * si oui inscrire si nécessaire
        * si non desinscrire si nécessaire
  * => peut être très couteux en terme d'éxécution
    * il faut chercher/ faire des requêtes optimisées
    * la tâche devrait être déportées dans les cron
        * serveur à part pour les plfs utilisant beaucoup de plugins available
    * activable ou non
### indication code
* Pour chercher l'optimisation
#### Vérification si un module est accessible à un utilisateur ou non
```php
$modinfo = get_fast_modinfo($course);
$cm = $modinfo->get_cm($cmid);
if ($cm->uservisible) {
    // User can access the activity.
} else if ($cm->availableinfo) {
    // User cannot access the activity, but on the course page they will
    // see a link to it, greyed-out, with information (HTML format) from
    // $cm->availableinfo about why they can't access it.
} else {
    // User cannot access the activity and they will not see it at all.
}

```
ou
```php
\core_availability\info_module::is_user_visible($cm->id, $userid)
```
mais recharge le module à chaque fois

derrière c'est `get_fast_modinfo` qui récupère la totalité des infos pour un module incluant sa visibilité
* cette get_fast_modinfo fonctionne avec des caches pour plus d'efficacité => bon point

#### récupération de la liste des utilisateurs autorisés à accéder à un module à partir d'une liste d'utilisateurs
```php
$info = new \core_availability\info_module($cm);
$filtered = $info->filter_user_list($users);
```
### optimisations possibles
#### identifier les modules porteurs de restrictions
* colonne availability de  course_module non vide
* code json inclus qui pourrait permettre d'identifier
* une date de modification du module est inutile car les restrictions sans lien avec une modification du module de cours
* croisé avec le type de module on limite le nombre de modules à observer
#### filter pour enlever certains types de restrictions 
* par exemple la date
* on peut déjà filtrer en amont
```json
"{"op":"&","c":[{"type":"date","d":">=","t":1599458400}],"showc":[true]}"
```
* on pourait se baser sur uen regex qui passe alors dans la requête 
  * vérifier si possible côté sql
    * peut probable
    * si non php
* ajout d'un paramètre de plugin pour filtrer d'autres chaines availability
  * anticiper est un plus
  
## On ne prend pas en charge les restrictions
* on ne prend pas en charge les restrictions
* paramètre
* permet de ne pas activer les cron de recherche de restriction
* si pas activé toute inscription déclenche une inscription RC
## Déporter l'inscription RC
### A RC
* est ce faisable? à priori non
### Apli tierce qui communique avec moodle
* ?
* là je vois pas
* couteux, contraignant

# Biographie
* [https://docs.moodle.org/dev/Availability_API](https://docs.moodle.org/dev/Availability_API)
* [https://docs.moodle.org/dev/Availability_conditions](https://docs.moodle.org/dev/Availability_conditions)


