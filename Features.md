# Supported Item Types

### Clothing
Any and all types of clothing, including accessories.

Clothing items can bring their own implementation, allowing for completely new game mechanics, e.g. the Ski Goggles from [Clothing-Pack](https://github.com/WulfMarius/Clothing-Pack) reduce the brightness while worn.

### Food / Drink
Consumable food and drink items, including things that can / need to be cooked.  
These items may contain [[alcohol]] that can affect the player character.  
These items may be configured to contain multiple [[servings]].

### Generic Items
Items than don't have a primary function, but can still be carried around in the players inventory.  
These items can be configured to be harvestable, required for crafting or suitable for making fires.

### Tools
Either items that can be equipped to perform a specific function (like the rifle) or items that simply sits in the inventory and are required for a certain task (like the sewing kit).

Tool items can bring their own implementation, allowing for completely new game mechanics, e.g. the [Binoculars](https://github.com/WulfMarius/Binoculars) actually allows you to see far away things.


# Supported Item Behaviours

All behaviours can be attached to all items.

### Accelerant
Configure which items can be used as accelerants to increase the chance to successfully start a fire.

### Fire Starter
Configure which items can be used to start fires and how effective they are.

### Harvestable
Configure which items can be broken down and which resources they yield.

### Repairable
Configure which items can be repaired and which tools and items are required for this.


# Blueprints

New [[blueprints|Blueprints]] can be defined for crafting existing or modded items.

# Radial

Items can be configured to appear in certain submenus of the radial control when they are present in the user's inventory.

# Loot Tables

New items can be added to the existing loot tables and then spawn randomly while the player searches containers.

# Spawns

New items can be made to [[spawn|Gear-Spawns]] in locations with a configurable probability ("fixed" / "chance-based").