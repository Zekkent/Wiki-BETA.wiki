<img src="https://github.com/Zekkent/Wiki/blob/main/image/MapInventoryBanner.png" alt="Map Inventory Banner" width="100%"><br><br>
Map Inventory is a plugin that adds a new interactive inventory that has a grid and shows an icon into the _RPG Maker MV_ and _MZ_. This plugin is a separate feature from [Alpha ABS Plugin](http://kagedesuworkshop.blogspot.com/p/alpha-abs.html). There are two versions available for map inventory, so before we dig deeper into how to use this plugin, it is good to take a look at [this page](http://kdworkshop.net/plugins/map-inventory/) to find out which version do you want to use and how to get them.

Some note that you might want to know about this plugin: <br>
⚠️ At the moment, this plugin is intended to work with a mouse <br>
⚠️ Since build 1.5, _PKD_MapInventory.js_ work for both _RPG Maker MV_ and _MZ_ <br>
⚠️ By default, map inventory doesn't have a sound effect when opened. But you can add them by editing the .json setting file <br>
⚠️ This plugin is not working together with _Alpha ABS Plugin_, so if you already use that you don't need _Map Inventory Plugin_ <br>

<hr>

### Installation
1. Extract the file that you have downloaded
2. Copy the _data_ and _img_ folder and then paste it into your project folder <br><br>
   <img src="https://github.com/Zekkent/Wiki/blob/main/image/dataimg.png"><br><br>
3. Copy the PKD_MapInventory.js and paste it into _Your Project Folder_/js/plugins/ <br><br>
   <img src="https://github.com/Zekkent/Wiki/blob/main/image/js.png"><br><br>
4. Load the plugin in the plugin manager <br><br>
   <img src="https://github.com/Zekkent/Wiki/blob/main/image/PluginManagerInventory.jpg">

<hr>

<!-- Cut Here if you wanted to separate the wiki into pieces -->

### Visual Chest
There are two types of Visual Chest
* _Visual Chest_: A visual chest where you could choose which item you wanted to take and which one you don't. This chest can only be opened once. Otherwise, the chest won't work as it intended to be and will spawn infinite items. <br><br>
To create this chest you can use plugin command ```ABS VisualChest``` followed by 4 event command that you wanted to add: ```Change Gold```, ```Change Items```, ```Change Weapon```, or ```Change Armor``` <br><br>
⚠️ ```Change Gold``` only work with Map Inventory on build 1.7 and higher<br>
⚠️ After creating _Visual Chest_, you have to add a self switch, so the _Visual Chest_ won't spawn unlimited items <br><br>
<img src="https://github.com/Zekkent/Wiki/blob/main/image/Visual%20Chest.jpg"><br><br>
You can also give a name to the chest by adding a name parameter after the plugin command: ```ABS VisualChest NAME``` <br>
For example ```ABS VisualChest Treasure``` would result in: <br><br>
  <img src="https://github.com/Zekkent/Wiki/blob/main/image/Visual%20Chest%20Name.png">