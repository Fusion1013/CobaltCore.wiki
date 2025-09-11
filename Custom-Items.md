# Creating Custom Items
Items created through the Core Item System can be very complex. They can be created through code, or through YML-files. If created through code, they need to be registered using the **CustomItemManager**, and if through YML-files, they need to be in the plugins **items** folder.
**Registering an item through code:
```
public static final ICustomItem TUTORIAL_ITEM = CustomItemManager.register(new CobaltItem.Builder("tutorial_item")
   .build());
```

## Tutorial
For this tutorial, we will be going through all of the basic options for item creation, then go into a few more complicated topics and provide additional links that provide deeper knowledge.

## Item Anatomy
There are 4 main sections to most items, which we will cover one at a time:
* **Base Properties**: Basic properties of an item, such as Display Name, Lore and Visuals
* **Enchantments**: This will touch on the Enchantment system, and how you can use it to create custom effects that can be used across multiple items.
* **Crafting Recipes**: Will let you define custom crafting recipes for your items, both for vanilla crafting stations, as well as custom crafting stations.
* **Item Components**: This system integrates with the Action System, in order to define custom behavior for items.

## Base Properties
All items must have an **Internal Name**. This is the name that will be used to refer to the item in the code. Should be unique for all items. Will not impact visuals of the item. The internal name is added through code:
```
Code: ...new CobaltItem.Builder("internal_name")...
YML: internal_name: your_internal_name
```

### Optional Parameters
**Material**:
```
Code: .material(Material.CLOCK)
YML: material: clock
```

**Model Data**:
If possible, use `item_model` instead
```
Code: .modelData(1337)
YML: model_data: 1337
```

**Item Model**:
```
Code: .itemModel("")
YML: item_model: ""
```

**Display Name**:
```
Code: .itemName("Tutorial Item Name")
YML: display_name: "Tutorial Item Name"
```
**NOTE**: Most item properties that take a string value get automatically passed through HexUtils, meaning color codes can be used to style text.

### Metadata
Some items can have extra metadata, such as books.

**Book Author**:
```
YML: book_author: ""
```

**Book Generation**:
Options: ["original","tattered","copy_of_original","copy_of_copy"]
```
YML: book_generation: ""
```

**Book Text**:
```
YML:
book_text:
 - "page 1 text"
 - "page 2 text"
```

## Enchantments

## Crafting Recipes

## Item Components
See [[Item Components]] for a list of all Components