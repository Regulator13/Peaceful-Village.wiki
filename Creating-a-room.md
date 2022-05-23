## Creating a Room
To create a new part of the map, you will make a new room, follow these instructions:

1. Duplicate an existing room
2. Right click on the room and rename it to `rm_<map x coordinate>_<map y coordinate>`. For example `rm_04_12` for a room at (4, 12) on the map.
3. Go to `scr_setup_rooms` in the scripts tab
4. Add a spawn list with the correct room index that shows all enemies that can spawn in that room. (List of enemies in `scr_structures`)