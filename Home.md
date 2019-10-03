Le projet a été fait en [Kotlin](https://kotlinlang.org/) car c'est le langage que je privilégie pour développer sur Android.

Je pense que du JavaScript aurait été plus adapté du fait de son support intégré du JSON et du fait que ce langage est faiblement typé.

Les fichiers .geojson sont traités comme des .json classique dans l'application
Le fichier de base est belgium/admin_level_6.geojson qui contient les provinces belges

L'objectif est d’insérer la région bruxelloise dans la liste de features du fichier admin_level_6.geojson.

Tout les objets JSON sont convertis en classes kotlin typées a l'exception de l'objet _attributes_ qui contient trop de champ facultatif. L'objet _attributes_est simplement convertit en type de base "Any" (Object en java)

On récupère la feature de la région brusseloise grâce à son id et on l'insère dans la liste de feature de la province.

