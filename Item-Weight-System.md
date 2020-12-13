⚠️ Only available in Map Inventory PRO <br>
⚠️ Available since build 1.3

Item Weight System is a feature of Map Inventory that add a weight functionality to the item. This system will add a new limit to the item that the player brings and introduce a new way the player handles their inventory.

![Weight](https://github.com/Zekkent/Wiki-BETA/blob/main/image/Weight.png)

![Weight](https://github.com/Zekkent/Wiki-BETA/blob/main/image/WeightNotify.gif)

<hr>

### Getting Started
The first thing that you have to do to activate the _Weight System_ is to make sure that the _Weight system parameter_ is ON (true), and then you have to set the _Max Weight Variable_ for the weight system. This variable will be used to store the number of the maximum weight that the player can hold. <br>

![Weight](https://github.com/Zekkent/Wiki-BETA/blob/main/image/WeightGettingStarted.png)

By default, each item has the default weight of 1, but you can modify the weight of each item by adding a note tag ```<weight:X>``` where X is the weight of the item. You can also make equipment increase the max weight of the player if equipped by adding ```<weightStore:X>```

![Weight](https://github.com/Zekkent/Wiki-BETA/blob/main/image/DefaultWeight.png)

![Weight](https://github.com/Zekkent/Wiki-BETA/blob/main/image/WeightNoteTag.png)

![Weight](https://github.com/Zekkent/Wiki-BETA/blob/main/image/Increase.gif)
![Weight](https://github.com/Zekkent/Wiki-BETA/blob/main/image/WeightStore.png)

You can also add some slowdown or other effect when the player is _overweight_ by adjusting the plugin parameter

![Weight](https://github.com/Zekkent/Wiki-BETA/blob/main/image/Slowdown.png)
