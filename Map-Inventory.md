<img src="https://github.com/Zekkent/Wiki/blob/main/image/MapInventoryBanner.png" alt="Map Inventory Banner" width="100%"><br><br>
Map Inventory is a plugin that adds a new interactive inventory that has a grid and shows an icon into the _RPG Maker MV_ and _MZ_. This plugin is a separate feature from [Alpha ABS Plugin](http://kagedesuworkshop.blogspot.com/p/alpha-abs.html). There are two versions available for map inventory, so before we dig deeper into how to use this plugin, it is good to take a look at [this page](http://kdworkshop.net/plugins/map-inventory/) to find out which version do you want to use and how to get them.

Some note that you might want to know about this plugin: <br>
⚠️ At the moment, this plugin is intended to work with a mouse <br>
⚠️ Since build 1.5, _PKD_MapInventory.js_ work for both _RPG Maker MV_ and _MZ_ <br>
⚠️ Map Inventory's visual setting file (.json) located in the _data/PKD_MapInventorySettings.json_ <br>
⚠️ By default, map inventory doesn't have a sound effect when opened. But you can add them by editing the .json setting file <br>
⚠️ This plugin is not working together with _Alpha ABS Plugin_, so if you already use that you don't need _Map Inventory Plugin_ <br>
⚠️ Due to the different plugin command systems for MZ, the MV plugin command won't work in MZ. So, for MZ extra script calls have been added that imitate the plugin commands functionality (_See the plugin Help section_)

<hr>

### Installation
1. Extract the file that you have downloaded
2. Copy the _data_ and _img_ folder and then paste it into _your project folder_ <br><br>
   <img src="https://github.com/Zekkent/Wiki/blob/main/image/dataimg.png"><br><br>
3. Copy the PKD_MapInventory.js and paste it into _Your Project Folder_/js/plugins/ <br><br>
   <img src="https://github.com/Zekkent/Wiki/blob/main/image/js.png"><br><br>
4. Load the plugin in the plugin manager <br><br>
   <img src="https://github.com/Zekkent/Wiki/blob/main/image/PluginManagerInventory.jpg"><br><br>
5. Playtest your game <br>

<hr>

### Getting Started
* By default, you can open the _Map Inventory_ by pressing "i" on the keyboard. But you can change it in the plugin parameter.<br><br>
  <img src="https://github.com/Zekkent/Wiki-BETA/blob/main/image/OpenInventory.jpg">

* You can also hide some categories if you want by editing the setting file (.json) that located in the 📁/data/PKD_MapInventorySettings.json <br>
Just set the categories that you wanted to hide to "false". Also, don't forget to edit the position of the categories, because when you hide certain categories, they will not be centered anymore.

  ![Category](https://github.com/Zekkent/Wiki-BETA/blob/main/image/CategoryHide.jpg)
  ![Category](https://github.com/Zekkent/Wiki-BETA/blob/main/image/Category.jpg)
  ![Category](https://github.com/Zekkent/Wiki-BETA/blob/main/image/CategoryMargin.jpg)

* If you hover over equipment (weapon or armor) and then scroll using the mouse you will see an _Equipment’s statistic table_. <br>
You can show full stats with _Equipment’s statistic table_ or just show the stats that you get from that equipment.

  ![Category](https://github.com/Zekkent/Wiki-BETA/blob/main/image/StatsParam.png)

  _Equipment’s statistic table_ works differently when you have only one hero or the entire party. _Equipment’s statistic table_ also work differently on equipped and unequipped items.

  ![Category](https://github.com/Zekkent/Wiki-BETA/blob/main/image/Table1.png)

  ![Category](https://github.com/Zekkent/Wiki-BETA/blob/main/image/Table2.png)