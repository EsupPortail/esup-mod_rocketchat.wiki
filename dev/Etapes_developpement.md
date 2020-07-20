# Etape/découpage des développements
## Objectifs
* travail en équipes
## Côté rocketchat pur
* un compte moodle avec jeton et droits
* :warning: voir si possible de le limiter
## API rocketchat moodle
* communication entre moodle et rocketchat
* utilisation d'un framework? spore?'
### processus métiers
#### CRUD des groupes privés/room
##### côté bdd
* stockage correspondance moodle cmid (course module id) -> idroom rocketchat

#### CRUD utilisateurs
* vérification compte déjà existant
* création éventuelle avec username moodle ét mail moodle'
##### côté bdd
* stockage correspondance moodle userid -> uid user rocketchat

#### Inscriptions désinscriptions des utilisateurs
* notion de rôle rocketchat en fonction du rôle moodle sur le module

## Evênement moodle
Fichiers db/events.php et observer.php
user_deleted : vérifier si le compte est dans rocket chat si oui le desactive 
* course_deleted
* module_deleted 
* module_updated 
* group_member_added|removed
* user_enrolment_created|updated
* :warning: TODO chercher s'il n'y pas d'autres evt

## Restriction d'accès au module
:warning: TODO , voir comment bien le prendre en compte pour les inscriptions/desinscriptions aux rooms rocketchat

## Administration Moodle
fichier settings.php
* variables de setting de type mod_rocketchat/variable
* setting de choix du displayname rocketchat avec formattage possible à partir des variables de la table user
* préfixe du nom du canal créé

## Administration du moodle
* ouvrir dans une nouvelle fenêtre / onglet / iframe  -> fonctionnalité par défaut des plugins de type moodle


