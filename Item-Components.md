# Overview
Item Components modify advanced behavior of items. All variables loaded from files are optional. Example variables show the default variable value.

Some Components implement the Actions System. For a full list of all actions, see [[Actions]]

## Action Bar Component
**NOTE: THE ACTION BAR COMPONENT IS MAINLY USED FOR TESTING. IT MIGHT WORK DIFFERENTLY OR FULLY STOP WORKING IN FUTURE VERSIONS**

**File Structure:**
```
- actionbar_component
   component: "Component Text"
```
## Charge Component
**File Structure:**
```
- charge_component
   action_bar_text: "-- < [ Charge: [VALUE]% ] > --" ## The text that should be displayed when the item is held. [VALUE] will get replaced by the percentage charged value
   display_on_zero: true ## True if the action bar should get displayed when the charge percentage is at 0
   charge_time: 20 ## The time in ticks it takes to charge the item
   charge_requirements: ## Required actions that must be completed for each charge tick
      - action1
      - action2
      - ...
   reset_on_stop_charge: true ## True if the charge progress should be reset when it stops charging
   activation_actions: ## The actions to execute when the charge is released. Only accepts LivingEntityAction's
      - action1
      - action2
      - ...
```