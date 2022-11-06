# Overview

## Audio
**File Structure:**
```
audio_action:
   sound: cobalt.poof
   category: master
   volume: 1
   pitch: 1
   sound_target: all ## The target of the sound [all, self]
```

## IsSneaking
**File Structure:**
```
is_sneaking_action:
```

## Item Consume
**File Structure:**
```
item_consume_action:
   item: dirt
   count: 1 ## The number of items that will get consumed
```

## Velocity
**File Structure:**
```
velocity_action:
   xModifier: 0
   yModifier: 0
   zModifier: 0
   velocity: 1.0
   relative_axis: world ## The axis that the velocity should get applied relative to. [world, head]
```