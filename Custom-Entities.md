# Custom Entities
The Custom Entity System contains methods for creating and spawning custom entities. Custom Entities need to be registered through the CustomEntityManager in order to show up in game.

Example Entity:
```
public static final ICustomEntity EXAMPLE_ENTITY = CustomEntityManager.register(new CustomEntity.CustomEntityBuilder("example_entity", EntityType.ZOMBIE)
  .addExecuteOnSpawnModule(new EntityHealthModule(100))
  .addExecuteOnTickModule(new EntityBossBarModule("Example Entity", 10, BarColor.BLUE, BarStyle.SEGMENTED_6))
  .addExecuteOnDeathModule(new EntityDropModule(100, 2, new ItemStack(Material.DIAMOND), 0.2))
  .addAbilityModule(new ChargeAbility(8, 1, 5))
  .setCustomName("Example Entity")
  .build);
```
The above code creates a new `ICustomEntity` with the zombie as a base, 100 health, a bossbar with an activation range of 10 blocks, 100xp on death, a 20% chance to drop a diamond on death, the charge ability with a cooldown of 8 seconds, and with a custom name of "Example Entity". See below for a list of every `EntityModule` and `AbilityModule`, and how to create your own.

## Entity Modules
* **EntityAmbientSoundModule**: Adds ambient sounds to the entity.
* **EntityBossBarModule**: Adds a bossbar to the entity
* **EntityDropModule**: Adds a item and/or xp drops to the entity.
* **EntityEquipmentModule**: Adds equipment to the entity.
* **EntityHealthModule**: Adds health to the entity.
* **EntityPotionEffectModule**: Adds potion effects to the entity.
* **EntityStateModule**: Adds a `StateEngine` to the entity.

## Ability Modules
* **ChargeAbility**: Charges the nearest entity, damaging anything in its path.
* **RageAbility**: Increases the speed and strength of the entity for a few seconds.