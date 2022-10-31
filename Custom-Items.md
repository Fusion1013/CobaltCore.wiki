# Creating Custom Items
Items created through the Core Item System can be very complex. They can be created through code, or through YML-files. If created through code, they need to be registered using the **CustomItemManager**, and if through YML-files, they need to be in the plugins **items** folder.
**Registering an item through code:
```
public static final ICustomItem TUTORIAL_ITEM = register(new CobaltItem.Builder("tutorial_item")
   .build())
```

## Tutorial
For this tutorial, we will be going through all of the basic options for item creation, then go into a few more complicated topics and provide additional links that provide deeper knowledge.

##Item Anatomy
There are 4 main sections to most items, which we will cover one at a time:
* **Base Properties**: Basic properties of an item, such as Display Name, Lore and Visuals
* **Enchantments**: This will touch on the Enchantment system, and how you can use it to create custom effects that can be used across multiple items.
* **Crafting Recipes**: Will let you define custom crafting recipes for your items, both for vanilla crafting stations, as well as custom crafting stations.
* **Item Components**: This system integrates with the Action System, in order to define custom behavior for items.

## Base Properties

## Enchantments

## Crafting Recipes

## Item Components