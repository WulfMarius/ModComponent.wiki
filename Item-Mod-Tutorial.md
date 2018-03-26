Creating your own item mod with ModComponent involves 4 steps:

1. Having 3D models, sounds and icons for the items you want to make
2. Building an asset bundle with the Unity Editor
3. Installing your mod
4. Testing and fine-tuning

# 3D Models, Sounds and Icons
*TBD*


# Building an Asset Bundle

> For this step you need the correct version of Unity installed. (listed on [[For-Developers]]).

The easiest way to start your Unity project is to use the template project: https://github.com/WulfMarius/ModComponent/tree/master/Template (Download the [whole repository as zip](https://github.com/WulfMarius/ModComponent/archive/master.zip) and then copy the "Template" folder)

Ignore the contents of the folders "Editor" and "Plugins" for now, but do not delete them - They are required!

> Remember that you need to save your scene and project to prevent loss of work and data.  
Save when you feel like you completed a step and are confident that the current state of the project is good.  
Consider using a versioning system like [Git](https://git-scm.com/), even if you don't intend to share your mod (which you should really do!)

> You can take a look at the [example project](https://github.com/WulfMarius/ModComponent/tree/master/Example) to see how the finished result might look.


* Decide which name you want to use for your asset bundle and assign the folders "InventoryGridItems" and "Prefabs" and the file "Localization.csv" to the asset bundle with that name. Variants are not required.  
See section "Working with AssetBundles" in https://unity3d.com/learn/tutorials/topics/scripting/assetbundles-and-assetbundle-manager for how to do this.  
(If your mod requires additional assets, you will need to assign them to the asset bundle as well.)

* For each item you want to make, repeat the following steps:
  * Import your 3D model into the "Models" folder.
  * Create a new GameObject in the scene using the imported model
  * Add a collider.  
This collider is used for detecting items under the reticle. A BoxCollider is usually good enough.
  * Add the [[components|Auto-Mapper]] from ModComponent that you need/want and configure them accordingly.
  * Create a [prefab](https://docs.unity3d.com/Manual/Prefabs.html) from your finished GameObject and name it "GEAR_...", e.g. "GEAR_CarKey".  
This is very important, because a lot of the functions in TLD expect items to have a name like that.
  * Move your new prefab into the "Prefabs" folder.
  * Add a suitable inventory icon in the folder "InventoryGridIcons". (For details see [[Basic Item Configuration]])
  * Add the required texts to "Localization.csv". (For details see [[Basic Item Configuration]])


* Export the asset bundle with the menu item "Assets > Build AssetBundles"  
The asset bundle will be created as new file in the folder "AssetBundles" in your Unity project. The file will automatically receive the extension ".unity3d". Do not remove this extension - it is required by the Auto-Mapper.  
(The folder "AssetBundles" will be next to the "Assets" folder, so you won't see it in the Unity Editor. Use a file explorer instead.)


# Installing your Mod

> Make sure you have the latest version of ModComponent and AssetLoader installed.

* Create the folder "TheLongDark/mods/auto-mapped"
* Copy your asset bundle into this folder.  
*You can create additional subfolders inside "auto-mapped", this will keep it nice and tidy.*

Optional:
* Create a [[gear spawn configuration|Gear-Spawns]] for your item(s).  
*If you do not provide a spawn configuration, the only way to obtain your item(s) will be console commands and crafting.*
* Create a [[blueprint configuration|Blueprints]] for your item(s).  
*If you do not provide a blueprint configuration, the only way to obtain your item(s) will be console commands and finding it somewhere in the game.*
* Copy additional resources into the "auto-mapped" folder, e.g. sound banks, DLLs.  
*This is only required if your mod needs those additional resources.*


# Testing and Fine-Tuning

If you completed all of the steps above, you are ready to test your mod.  
Start The Long Dark and either resume a saved game or start a new one.

Using the console, you can add a new item to your inventory with  
`add [gearname]`

The "gearname" for your item(s) is either the "Console Name" you configured in the Unity Editor, or the name of the prefab without the leading "GEAR_".  
So `add carkey` (the gearname is case-insensitive) would add a new car key to your inventory (assuming such an item exists).  
(The console provides auto-complete for all known gearnames.)

Look into your inventory and you should see the item.  
It should have an icon, a name, description and properties (weight, etc.) according to your configuration.  
*This tests your basic configuration, icons and localization*

Drop the item and see if the reticle will react to it and show its name.  
*This tests your collider*

Move the item around and compare it with other existing items. See if its size, color and texture is good and matches what you wanted to have. Pick it up and rotate it in the inspect view.  
*This tests the size and look of your model*

The item should be back in your inventory now. See if it still has the correct icon and properties.  
*This tests if the item works properly when being found and picked up*

If you created an item with a primary function, e.g. food, test if you can use the item and see if it behaves correctly. Depending on what type of item you created, this can be more complex and require multiple steps. E.g. for clothing you might want to try and combine it with different other items to see how they overlap on the paper doll.

If you find anything that you want to change:
* quit The Long Dark
* go back to the Unity Editor and adjust the **prefab** (only the prefab is exported, not the GameObject in the scene)  
or the inventory icon in "InventoryGridIcons"  
or the texts in "Localization.csv"
* export the asset bundle
* copy the new asset bundle to "TheLongDark/mods/auto-mapped"
* start testing again
* repeat until you're satisfied with the result.