> The Auto Mapper is a new feature in ModComponent 1.2.0

Before the Auto Mapper it was necessary to write a small piece of C# code to integration new items using ModComponentWrapper. This was both repetitive and boring.

It also required that the mod author knows how to write C# code, how to use ModComponentWrapper and how to use an IDE to compile that code into a usable DLL.

The Auto Mapper completely replaces this mapping code with configuration done in the Unity Editor using [Components](https://docs.unity3d.com/Manual/Components.html) provided by ModComponentAPI.
If a mod uses only pre-existing behaviour (like [Food-Pack](https://github.com/WulfMarius/Food-Pack)), it can be created without writing a single line of code. Writing code will only be required for creating new behaviour.

## ModFoodComponent

[<img align="left" src="https://raw.githubusercontent.com/WulfMarius/ModComponent/master/Images/auto-mapper/unity-editor-mod-component.jpg" height="200">](https://raw.githubusercontent.com/WulfMarius/ModComponent/master/Images/auto-mapper/unity-editor-mod-component.jpg)

This component defines a consumable food or drink item.<br/>
Most items from [Food-Pack](https://github.com/WulfMarius/Food-Pack) use this component.
<br clear="all"/>

## ModCookableComponent

This component defines an item that can be cooked, but not eaten. When cooking finishes, the item will be replaced with another item.<br/>
The raw long-grain rice from [Food-Pack](https://github.com/WulfMarius/Food-Pack) uses this component and turns into cooked long-grain rice, which uses a ModFoodComponent.

## ModToolComponent

This component defines a usable tool.<br/>
The [Binoculars](https://github.com/WulfMarius/Binoculars) use this component.
> The binoculars use additional custom code because their behaviour is not part of the vanilla game.

## ModLootTableEntryComponent

[<img align="left" src="https://raw.githubusercontent.com/WulfMarius/ModComponent/master/Images/auto-mapper/unity-editor-mod-loot-table-entry-component.jpg" height="200">](https://raw.githubusercontent.com/WulfMarius/ModComponent/master/Images/auto-mapper/unity-editor-mod-loot-table-entry-component.jpg)

This component defines into which loot tables the item should be injected.

This allows to find modded items when searching containers like cupboards, car trunks or cargo containers.
<br clear="all" />
> Use one component per loot table.

## ModSpawnLocationComponent

[<img align="left" src="https://raw.githubusercontent.com/WulfMarius/ModComponent/master/Images/auto-mapper/unity-editor-mod-spawn-location-component.jpg" height="200">](https://raw.githubusercontent.com/WulfMarius/ModComponent/master/Images/auto-mapper/unity-editor-mod-spawn-location-component.jpg)

This component defines where the item should spawn directly in the game world.

This allows to place items in specific locations. Supports a spawn chance so the find might not be guaranteed.
<br clear="all" />
> Use one component per spawn location.<br/>
> Obtaining the necessary data for a spawn location is currently a bit tricky (e.g. spawning the item with DeveloperConsole, placing the item in-game, forcing a save, reading the data from the save game.)<br/>
> I created my own tool to get that information directly from the running game without the need to save and shall include that in future releases.