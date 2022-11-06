**DEPENDENCIES**
- FEATURE: Added dependencies to support **Paper-NMS**
- UPDATE: Updated **CommandAPI** from version **8.3.1** to version **8.5.1**

**LOCALIZATION**
- UPDATE: Added localization strings for Object command feedback

**LOOT TABLES**
- UPDATE: Added support for randomly enchanting loot item to **LootEntry**

**OBJECT MANAGER**
- FEATURE: Automatically generate commands based on object data provided by default objects
- FEATURE: New automatically generated object command: **/object <identifier> create <location>**
- FEATURE: New automatically generated object command: **/object <identifier> set <uuid> <value_key> <value>**
- FEATURE: New automatically generated object command: **/object <identifier> info <uuid>**
- FEATURE: New automatically generated object command: **/object <identifier> list**
- FEATURE: New automatically generated object command: **/object <identifier> remove <uuid>**
- FEATURE: New automatically generated object command: **/object <identifier> add_list_item <uuid> <value_key> <value>**
- FEATURE: Integrated Activatable system from CobaltMagick into Object System
- FEATURE: New automatically generated activatable object command: **/object <identifier> toggle <uuid>**
- FEATURE: Integrated Activator system from CobaltMagick into Object System
- FEATURE: New automatically generated activator object command: **/object <identifier> add <uuid> <activatable_uuid>**
- FEATURE: New automatically generated activator object command: **/object <identifier> remove <uuid> <activatable_uuid>**

**PARTICLE GROUPS**
- UPDATE: Added integrity setter to builder

**PARTICLE STYLES**
- FEATURE: New particle style: **ParticleStyleBoids**
- FEATURE: New particle style: **ParticleStyleCircleText**
- FEATURE: New particle style: **ParticleStyleSquare**
- UPDATE: Added builder class to **ParticleStyleText**

**SIMULATION**
- FEATURE: New simulation method: **Boids**

**UTIL**
- FEATURE: New utility class: **EasingUtil**
- UPDATE: Added new methods to **ItemUtil** for adding enchantments to items
- UPDATE: Added new methods to **JsonUtil** converting different data structures to & from JsonObject's: **ItemStack**, **Location**, **Material[]**, **Material[][][]**, **Vector**