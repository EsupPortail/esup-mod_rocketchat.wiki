Il existe une API PHP Rocket qui a été forkée un certain nombre de fois, à voir ce qu'on utilise, sachant que toute la partie "Écrire des messages" ne nous intéresse pas : https://github.com/Fab1en/rocket-chat-rest-client/network.

Nous avons forké cette API et nous sommes en train de l'adapter à nos besoins : https://github.com/EsupPortail/rocket-chat-rest-client/

Voici un résumé des fonctions de notre client (au 1 septembre 2020) :
### Channel
create()
info()
postMessage()
close()
delete()
kick($user)
invite($user)
addOwner($user)
removeOwner($user)

### Client
list_users()
list_groups()
list_groups_all()
list_channels()

### Group
create()
info()
postMessage()
setAnnouncement()
close()
archive()
unarchive()
delete()
kick()
invite()
addOwner()
removeOwner()
addModerator()
removeModerator()
members()

### Settings
get()
update()
check()
saveToFile()
updateRemote()

### User
info()
create()
delete()
print_info()
