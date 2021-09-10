# Map Configuration

```
world_name: saloon

waiting_spawn: 0.5 128. 45.5
delete_waiting_platform: true
waiting_platform_bounding_box:
  - 3. 129. 42.
  - -3. 126. 48.

void_enabled: true
void_level: 70.

building_time: 180
building_coins: 100

attack_time_limit: 480
first_to_five_stars_time_limit: 480

border_x: 0

max_z: 86.
min_z: 2.

max_y: 122.

attacker_base_prot_max_z: 20.

# This refers to the base that each team is DEFENDING.
bases:
  - RED:
      defender_spawns:
        - -27.5 111. 83.5 -180. 0.
      # This is a list of lists. Each sub-list inside the main list is one bounding box, with two opposite corners.
      defender_bounding_boxes:
        - - -31. 0. 85.
          - -26. 255. 81.
      objective: -21.5 111.5 74.5
      attacker_spawns:
        - -22.5 106. 11.5 0. 0.
      attacker_buff_shops:
        - -19.5 106. 14. 90. 0.
      item_shops:
        - -19.5 106. 12.5 90. 0.
        - -29.5 111.06250 82.5 -65. 0.
      emerald_spawns:
        - -16.5 106.5 58.5

  - BLUE:
      defender_spawns:
        - 29. 111. 83.5 -180. 0.
      defender_bounding_boxes:
        - - 26. 0. 85.
          - 31. 255. 81.
      objective: 35.5 111.5 74.5
      attacker_spawns:
        - 34.5 106. 11.5 0. 0.
      attacker_buff_shops:
        - 37.5 106. 14. 90. 0.
      item_shops:
        - 37.5 106. 12.5 90. 0.
        - 27.5 111.06250 82.5 -65. 0.
      emerald_spawns:
        - 40.5 106.5 58.5

# https://helpch.at/docs/1.8/index.html?org/bukkit/Material.html
placeable_blocks:
  - WOOL
  - STAINED_CLAY
  - STAINED_GLASS
  - WOOD
  - COBBLESTONE
  - WEB
  - GRAVEL
  - CACTUS

breakable_blocks:
  - DEAD_BUSH
  - CACTUS
  - RED_ROSE
  - WEB
```

## Explanation

**Note:** Coordinates can take float values and yaw/pitch!

`world_name`: The name of the world to be used as the map. A world's name is the same as a world's directory name.

`waiting_spawn`: The coordinates of the map's waiting area, in `x y z yaw pitch`. This is where players will spawn when they are moved to the game world before the game's building phase starts.

`delete_waiting_platform`: Whether or not the waiting area defined in `waiting_platform_bounding_box` should be deleted when the game starts and players are moved out of it.

`waiting_platform_bounding_box`: A list of **two** coordinates representing opposite corners of the waiting area. When `delete_waiting_platform` is enabled, everything within these corners will be removed when the game starts.

`void_enabled`: Whether or not players should be killed when they go below `voidLevel`.

`void_level`: The minimum y-value players can place blocks. When `void_enabled` is true, players below this y-value will be killed.

`building_time`: Number of seconds the building phase will take.

`building_coins`: Number of coins players will have during the building phase.

`attack_time_limit`: The number of seconds each round of the attack phase will take.

`first_to_five_stars_time_limit`: The number of seconds each round of the attack phase will take when the First to Five Stars game modifier is enabled.

`border_x`: The center-line between the two map bases. Players will not be able to cross this line and go between the two sides of the map.

`max_z`: The maximum z-value players can move and place blocks.

`min_z`: The minimum z-value players can move and place blocks.

`max_y`: The maximum y-value players can place blocks.

`attacker_base_prot_max_z`: The maximum z-value the attacker's spawn protection will extend to. Defenders will not be able to move, attack, or place blocks into this area.

`emerald_spawn_delay`: The number of seconds in-between each emerald spawn.

`placeable_blocks`: A list of `Material`s representing blocks players can place. See [this list of `Material`s](https://helpch.at/docs/1.8/index.html?org/bukkit/Material.html).

`breakable_blocks`: A list of `Material`s representing blocks players can break. See [this list of `Material`s](https://helpch.at/docs/1.8/index.html?org/bukkit/Material.html).

## Map Bases

The map bases takes the form of a list of [maps](https://www.javatpoint.com/yaml-mapping) of maps. It sounds complex but if you just copy the pre-made map configs you should be fine.

`bases`: A list of team colors. Currently, you can only use `RED` and `BLUE`.

`RED`/`BLUE`: A map of maps. Holds all of the values for the `RED` base. The `RED` is the base that `RED` is **defending**.

`defender_spawns`: A list of coordinates representing the defending team's spawn-points. When someone spawns, the game will choose a random point from this list.

`defender_bounding_boxes`: A list of lists representing the spawn protection bounding boxes for each defender spawn-point. Inside each main list item should be two inner list items, each representing opposite corners of the bounding box. Attackers will not be able to move, attack, or place blocks into this area.

`objective`: The coordinates of the attacker's objective, the nether star. A nether star will be spawned in this location.

`attacker_spawns`: A list of coordinates representing the attacking team's spawn-points. When someone spawns, the game will choose a random point from this list.

`attacker_buff_shops`: A list of coordinates representing the locations of the attacking team's buff shop NPCs.

`item_shops`: A list of coordinates representing the locations of the base's item shop NPCs. There is no difference between attacker and defender item shops.

`emerald_spawns`: A list of coordinates representing the emerald spawn-points.

# Requirements

The map is currently required to have the attackers on the Northern side of the map, and defence on the Southern side.

# Example Config

This can be found in src/main/resources/maps/map_saloon.yml

# How to configure a map
### This is currently outdated and will be updated ASAP

## world_name:
This is the name of the world which the map is in, unless you use a multiword plugin this is likely the name of the map you downloaded or 'world'

## waiting_spawn:
The coordinates which you spawn in when the game countdown begins, this **must** have decimals after the number even if there is no decimal places. These can not be separated by a comma. <br/><br/> 
Eg. waiting_spawn: 0.5 128. 45.5

## waiting_platform_bounding_box:
The bounding box of the highest and lowest coordinate of the waiting spawn. This must be in a 3d shape. <br/><br/> 
Eg. waiting_platform_bounding_box:   
    - 3. 129. 42.   
    - -3. 126. 48.   

## void_enabled:
Wether you would like players to die when they go below a certain Y level. Defaults too true. Boolean value.

## void_level:
Level that if the above is enabled you should die. Requires a decimal after the number. <br/><br/> 
Eg. void_level: 70.

## max_z:
The furthest Z you can go in the arena. Requires decimal after the number. <br/><br/> 
Eg. max_z: 88.

## minute_z:
The least Z you can go in the arena. Requires decimal after the number <br/><br/> 
Eg. min_z: 2.

## max_y:
The highest Y level you can go in the arena. Requires decimal after the number.<br/><br/> 
Eg. max_y: 122.

## attacker_base_prot_max_z:
How far the attacker spawn protection is, gives protection for every Z below this number. Requires decimal after the number. <br/><br/> 
Eg. attacker_base_prot_max_z: 20.

# Bases:

Each colour requires an entry here, by default red & blue. You repeat the below for each side following syntax in example document.

## defender_spawns:
Coordinates for the defender to spawn at in a list.

## defender_bounding_boxes: 
Spawn protection, use same as waiting_platform_boundary_box But write it as a list

## objective: 
Where the star spawns in coordinates.

## attacker_spawns:
Coordinates for the attacker to spawn in a list.

## item_shops:
Coordinates for the item shop NPC's to spawn at. List for both Defender and attacker.

## attacker_buff_shops:
Coordinates for the NPC where you spend gamer points. Is a list.

## emerald_spawns:
Can be a list of coordinates where emeralds will spawn, but can be a singular value in list form.

# Block related things

## placeable_blocks
List of values from https://helpch.at/docs/1.8/index.html?org/bukkit/Material.html that can be placed

## breakable_blocks
List of values from above link which can be broken.
