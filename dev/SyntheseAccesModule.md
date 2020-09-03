# Prise en charge de la restriction d'accès dans le plugin module rocket chat
## Synthèse rapide
au vu de l'analyse faite dans ce [document](./AnalyseRestrictionAccesModule)
* La prise en charge des restrictions d'accès au module peut être couteuse
  * les restrictions d'accès sont calculées selon les règles de chaque plugins de restriction d'accès + pas forcément en bdd mais plutôt du code qui fait le calcul
la restriction varie dans le temps
  * on n'a pas de notion de changement d'état du droit d'accès donc côté RC on ne peut pas savoir quand ça change à moins de lancer des crons mais là c'est alors ça peut être horriblement couteux...

* une première version serait de ne pas prendre en compte les restrictions d'accès => on perd par exemple la notion de restriction par groupe
  * il faudrait regarder s'il est possible d'exclure les restrictions dans les paramètres d'un module (code moodle coeur à étudier)
* une deuxième version serait de choisir de laisser la possibilité de faire de la restriction mais optionnel car possiblement couteux en ressource
  * une optimisation est indispensable
  * le document [analyse](./AnalyseRestrictionAccesModule) contient déjà des pistes dans ce sens



