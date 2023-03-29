Welcome to the ArmorPlaceholders wiki!

What is ArmorPlaceholders? It uses PlaceholderAPI (PAPI) to return a number based on the items a player is holding and equipped with.<br>
To use ArmorPlaceholders you must have [**PlaceholderAPI**](https://www.spigotmc.org/resources/placeholderapi.6245) installed

**Available Placeholders**

`%armorplaceholders_calculate%` - This is how you return the score from PlaceHolderAPI.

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
  NETHERITE_HELMET: 6
  NETHERITE_CHESTPLATE: 6
  NETHERITE_LEGGINGS: 6
  NETHERITE_BOOTS: 6
```

**Config Options**

|Config Line Option|Description
|:-:|:---
|`:`|
|`:`|
|`:`|
|`:`|
|`:`|
|`item-default-value:`|Every item will default to this score value, unless the material has a specific value assigned to it
|`final-scale:`|After all values are added up, this value will be multiplied to it for the final return value
|`final-scope-cap:`|The maximum possible return value
|`enchantment-default-value:`|Each enchantment will default to this value, unless a specific value has been assigned to it
|`enchantment-level-scale:`|For every level of enchantment, this value will be added to it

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
[00:12:38 INFO]: helmet: NETHERITE_HELMET, score: 7.0
chestplate: NETHERITE_CHESTPLATE, score: 7.0
leggings: NETHERITE_LEGGINGS, score: 7.0
boots: NETHERITE_BOOTS, score: 7.0
minecraft:fire_aspect, value: 20.0, lvl: 1, lvl-scl: 1.0
minecraft:knockback, value: 0.5, lvl: 1, lvl-scl: 1.0
minecraft:looting, value: 0.5, lvl: 3, lvl-scl: 1.0
minecraft:mending, value: 30.0, lvl: 1, lvl-scl: 1.0
main item: NETHERITE_SWORD, score: 63.0
items checked: 5, result: 91.0
```