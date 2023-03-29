Welcome to the ArmorPlaceholders wiki!

What is ArmorPlaceholders? It uses PlaceholderAPI (PAPI) to return a number based on the items a player is holding and equipped with.<br>
To use ArmorPlaceholders you must have [**PlaceholderAPI**](https://www.spigotmc.org/resources/placeholderapi.6245) installed

**Available Placeholders**

`%armorplaceholders_calculate%` - This is how you return the score from PlaceHolderAPI.<br>
`%armorplaceholders_calc%` - Alternate shorter placeholder

**Example config**

In the config, you have default values for materials and enchantments.
It is optional to assign specific points to specific materials.

```yml
# ------------- Default Settings -------------

check-main-hand: true
check-offhand-hand: true
check-armor: true
only-include-defined-items: true
apply-damage-scale-to-enchantments: true

item-default-value: 1.0
enchantment-default-value: 0.5

use-item-damage-scale: true
enchantment-level-scale: 1.0

final-scale: 1.0
final-score-cap: 500

enchantments:
  SHARPNESS:
    1: 11.0
    2: 22.0
    3: 33.0
    4: 44.0
    5: 55.0

materials:
  WOODEN_SWORD: 2.0
  STONE_SWORD: 3.0
  IRON_SWORD: 7.0
  GOLDEN_SWORD: 3.0
  DIAMOND_SWORD: 12.0
  NETHERITE_SWORD: 17.0
```

**Config Options**

|Config Line Option|Description
|:-:|:---
|`check-main-hand:`|If true then items in the player's main hand will be counted
|`check-offhand-hand:`|If true then items in the player's off-hand will be counted
|`check-armor:`|If true then any armor the player has equipped will be counted
|`only-include-defined-items:`|If true then only items defined in the materials section of the config will be counted
|`apply-damage-scale-to-enchantments:`|When set to true and `use-item-damage-scale` is also set to true then enchantment score are also affected by the item's damage amount
|`item-default-value:`|Every item will default to this score value, unless the material has a specific value assigned to it
|`enchantment-default-value:`|Each enchantment will default to this value, unless a specific value has been assigned to it
|`use-item-damage-scale:`|If true then the amount of damage to an item affects the final score
|`enchantment-level-scale:`|For every level of enchantment, this value will be added to it
|`final-scale:`|After all values are added up, this value will be multiplied to it for the final return value
|`final-scope-cap:`|The maximum possible return value


The full configuration file can be seen [here](https://github.com/stumper66/ArmorPlaceholders/blob/main/src/main/resources/config.yml)

**Commands**

|Command|Description
|:-:|:---
|`Calculate`|Calculates the score of your items and shows verbose information on how it calculates the result. Can run against other players
|`Info`|Shows information about ArmorPlaceholders
|`Reload`|Reloads the configuration

Example of running calculate command:
```
> aph calculate PenalBuffalo
[21:19:13 INFO]:
------------------------------
[1] Helmet: Iron Helmet (+4.0)
[2] Chestplate: Netherite Chestplate (+13.0)
[3] Leggings: Diamond Leggings (+9.0)
[4] Boots: Golden Boots (+1.0)
[5] Main-Hand: Netherite Sword (+17.0)
  - Knockback 2 (+50.0)
  - Looting 3 (+58.0)
  - Sharpness 1 (+11.0)
  - Unbreaking 3 (+46.0)
[6] Off-Hand: Shield (+5.0)
------------------------------
Total result: 214.0
```

**Support**

Do you have questions, comments or feature requests?

Join the Discord Arcane Plugins: https://www.discord.io/arcaneplugins