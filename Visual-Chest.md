### Visual Chest
Visual Chest is a feature of _Map Inventory_ that allows you to create a chest that makes the player can choose which item they wanted to take from a chest. This is a better reward system compared to the chest that you could create in the RPG Maker using the Change Item event.

There are two types of Visual Chest
* _Visual Chest_: A visual chest where you could choose which item you wanted to take and which one you don't. This chest can only be opened once. Otherwise, the chest won't work as it intended to be and will spawn infinite items. <br><br>
To create this chest you can use plugin command ```ABS VisualChest``` followed by 4 event command that you wanted to add: ```Change Gold```, ```Change Items```, ```Change Weapon```, or ```Change Armor``` <br><br>
⚠️ ```Change Gold``` only work with Map Inventory on build 1.7 and higher<br>
⚠️ After creating _Visual Chest_, you have to add a self switch, so the _Visual Chest_ won't spawn unlimited items <br><br>
<img src="https://github.com/Zekkent/Wiki/blob/main/image/Visual%20Chest.jpg"><br><br>
You can also give a name to the chest by adding a name parameter after the plugin command: ```ABS VisualChest NAME``` <br>
For example ```ABS VisualChest Treasure``` would result in: <br><br>
  <img src="https://github.com/Zekkent/Wiki/blob/main/image/Visual%20Chest%20Name.png">