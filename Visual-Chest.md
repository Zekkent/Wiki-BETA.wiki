⚠️ Only available in Map Inventory PRO <br>
⚠️ Setting file for _Visual Chest_ was located in the 📁/data/PKD_MapChestSettings.json <br>
⚠️ Please keep in mind that Visual Chest is different from [Player Storage](https://github.com/Zekkent/Wiki-BETA/wiki/Player-Storage), especially _Visual Chest Stored_.
<br><br>
Visual Chest is a feature of _Map Inventory_ that allows you to create a chest that makes the player can choose which item they wanted to take from a chest. This is a better reward system compared to the chest that you could create in the RPG Maker using the ```Change Item``` event that forces the player to take all of the rewards. The common usage of _Visual Chest_ is to be used for a chest that contains treasure in a place such as a dungeon. <br>

<hr>

There are two types of Visual Chest
* _Visual Chest_: A chest where the player could choose which item you wanted to take and which one they don't. This chest can only be opened once. Otherwise, the chest won't work as it intended to be and will spawn infinite items. <br><br>
To create this chest you can use plugin command ```ABS VisualChest``` followed by 4 event command that you wanted to add: ```Change Gold```, ```Change Items```, ```Change Weapon```, or ```Change Armor``` <br><br>
⚠️ ```Change Gold``` only work with Map Inventory on build 1.7 and higher<br>
⚠️ After creating _Visual Chest_, you <b>have to add a self switch</b>, so the _Visual Chest_ won't spawn unlimited items <br><br>

  ![Visual Chest 1](https://github.com/Zekkent/Wiki/blob/main/image/Visual%20Chest%201.jpg)
  ![Visual Chest 2](https://github.com/Zekkent/Wiki/blob/main/image/Visual%20Chest%202.jpg)

  You can also give a name to the chest by adding a name parameter after the plugin command: ```ABS VisualChest NAME``` <br>
For example ```ABS VisualChest Treasure``` would result in: <br><br>
  <img src="https://github.com/Zekkent/Wiki/blob/main/image/Visual%20Chest%20Name.png"><br>

* _Visual Chest Stored_: a chest where the player could choose which item they wanted to take, a chest where the player can throw some items that they didn't want, and a chest that can be opened multiple times. This chest can remember the last item in this chest, so the player can take some items, close them, and then take the remaining ones. <br>
⚠️ Stored Visual Chests increase the size of the player's save data (save file) and memory, as they store all their items in memory <br>
⚠️ To improve game performance, you can use uAPI script calls:
  * ```uAPI.clearAllStoredChests()``` - clear all chests from memory
  * ```uAPI.clearStoredChestsOnMap()``` - clear all chests on current map
  * ```uAPI.clearStoredChestsOnMap(MAP_ID)``` - clear all chests on map MAP_ID

  TIP: If the player never returns to the current map that has many opened stored chests, just call uAPI.clearStoredChestsOnMap() before transfer player from this map. <br>

  To create a _Visual Chest Stored_ basically it is the same as creating _Visual Chest_ but now you will use ```VisualChestStored``` plugin command. Also, you don't need to use _self switch_ anymore. <br><br>
  ![Visual Chest Stored](https://github.com/Zekkent/Wiki/blob/main/image/VisualChestStored.jpg) <br><br>

  You can also give a name to the _Visual Chest Stored_. The method and the result are also the same as _Visual Chest_. <br>
  ```VisualChestStored StoredOne``` would result in: <br><br>
  ![StoredOne](https://github.com/Zekkent/Wiki/blob/main/image/StoredOne.jpg)

<hr>

### Visual Chest Stored for Specific Item
You can create _Visual Chest Stored_ that can only store a specific type of item, but first, you need to know about _[Custom Item Type](https://github.com/Zekkent/Wiki-BETA/wiki/Custom-Item-Types)_. To create it, you just have to add the second parameter after _chest name_. <br><br>
Plugin Command: ```VisualChestStored NAME TYPE|TYPE```
  * ```NAME``` - The name of the chest
  * ```TYPE``` - Item types that are allowed to be stored in this chest
  * ``` | ```  - Separator, if you want to allow to store multiple types of item <br><br>

For Example: ```VisualChestStored Ammunition Ammo|Grenade``` would result in : <br><br>
![StoredOne](https://github.com/Zekkent/Wiki/blob/main/image/Typed%20Chests.png)

<hr>

### Random Loot
You can create a _Visual Chest_ with a random reward by adding chance (comment) before each item that represents their drop chance percentage.

![StoredOne](https://github.com/Zekkent/Wiki/blob/main/image/chance.png)