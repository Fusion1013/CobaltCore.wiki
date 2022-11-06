**ACTIONS**
- FEATURE: Introduced Actions
- FEATURE: Actions are reusable objects that can be executed
- FEATURE: Supports loading from yml files
- FEATURE: New action type: **EntityAction**
- FEATURE: New action type: **LivingEntityAction**
- FEATURE: New action type: **LocationAction**
- FEATURE: New action type: **PlayerAction**
- FEATURE: New action: **AudioAction**
- FEATURE: New action: **IsSneakingAction**
- FEATURE: New action: **ItemConsumeAction**
- FEATURE: New action: **VelocityAction**
- INFO: For a full list of all Actions and how to utilize them, see [[Actions]]

**COMMANDS**
- UPDATE: **/setting set** now provides tab-completions for value options
- UPDATE: Added localized command result to **/cobalt reload items**
- REMOVED: **/cobalt update**
- REMOVED: **/cobalt fixitems**
- REMOVED: **/cobalt debug**
- REMOVED: **/cobalt test_bossbar**

**ENCHANTMENTS**
- UPDATE: Any enchantment can now be applied to enchanted books, regardless of EnchantmentTarget implementation

**ITEM COMPONENTS**
- FEATURE: Item Components now integrate the **Item Event System** for better performance
- FEATURE: New item component: **ChargeComponent**
- UPDATE: Now supports loading from yml files
- UDPATE: Item Components now use a **Component Factory**, instead of creating copies & overwriting values
- INFO: For a full list of all Item Components and how to utilize them, see [[Item Components]]

**ITEM LOADING**
- UPDATE: Item loading now prints the number of items loaded to console
- UPDATE: Item loading no longer spams console with loaded item names

**ITEM EVENT SYSTEM**
- FEATURE: New event: **HELD_TICK**
- FEATURE: New event: **TICK**

**LOCALE**
- UPDATE: Locale file names are no longer hard-coded, allowing for any language to be implemented through files

**BUGFIX**
- BUGFIX: Protected regions did not check for adventure gamemode when evaluating block break
- BUGFIX: Cobalt Items created through the **/cgive** command were always enchanted