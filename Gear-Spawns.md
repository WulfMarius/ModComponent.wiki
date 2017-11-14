> Since version 1.2.3

> **IMPORTANT**: Version 1.2.4 contains a critical bugfix for this feature.

Gear items (items that can be picked up) can be configured to appear additionally to the ones already present in the vanilla game.

The `GearSpawnReader` will look for configuration files in the directory `mods/gear-spawns`.

Any files in that directory ending with `.txt` will be treated as a gear spawn configuration file and processed accordingly. The name of the files does not matter.

## Configuration

### Scene
The scene of the item spawn must be defined first:

    scene=<SceneName>

All following item spawn definitions will use that scene, until another scene is defined.

### Item Spawn

An item spawn definition consist of the item's name and its position. Optionally a rotation and/or spawn chance can be configured:

    item=<ItemName> p=<Position> r=<Rotation> c=<SpawnChance>

* ItemName is the item's name as it appears in the DeveloperConsole. Items introduced by mods can be used as well.<br/>E.g.: `BasicBoots` or `CannedMangoes`
* The position is a Vector with 3 mandatory components separated by comma: x,y,z.<br/>E.g.: `1.23,2.34567,-123.456789`
* The rotation is a Vector with 3 mandatory components, representing the euler angles of the corresponding Quaternion.<br/>E.g. `0,-34.0374,0`<br/>The default value is `0,0,0`
* Spawn Chance is a numeric value representing the probability in per cent that the item actually spawns, so '100' or above means "will definitely spawn" and '0' or below means "will definitely not spawn". E.g.: `80.5`<br/>The default value is `100`


## Example
    # this line is a comment and will not be processed, neither will the empty line below
    
    # Pleasant Valley Farmstead
    scene=FarmhouseA
    item=Water500ml p=3.5729,0.8793,6.9064
    item=BeerBottle p=3.5851,0.8793,7.0168
    
    # Pleasant Valley
    scene=RuralRegion
    item=Rope p=1453.5633,48.7212,1029.07641 r=0,186.75,0 c=80

> This example can be downloaded [here](https://github.com/WulfMarius/ModComponent/releases/download/1.2.4/gear-spawns-example.zip)<br/>
> Simply extract the contents of the zip into the mods folder, then edit the existing file or create new ones.
