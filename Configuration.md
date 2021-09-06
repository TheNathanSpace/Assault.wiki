# config.yml
Assault's Config is very sensitive if it is configured incorrecty the plugin will fail to load.

## Default Config

You can find this under src/main/resources/config.yml

## Explanation


### lobby_world:
The world which the lobby resides in.

### lobby_spawn: 
Coordinates of the lobby spawn in X,Y,Z,Pitch,Yaw

### lobby_gamemode: 
Gamemode for the lobby, can be ADVENTURE, CREATIVE, SURVIVAL, SPECTATOR

### force_lobby_inventory: true
If false players can rearrange their inventory.

### map_list:
References maps in the maps/ directory.
Map files should be in the form map_[name].yml.
They can take these forms: saloon, map_saloon, saloon.yml, or map_saloon.yml.   
Eg. map_list:   
  - map_saloon



