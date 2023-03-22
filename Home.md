Welcome to the ArmorPlaceholders wiki!

What is ArmorPlaceholders? It uses PlaceholderAPI (PAPI) to return a number based on the items a player is holding and equipped with.

To use ArmorPlaceholders you must have [**PlaceholderAPI**](https://www.spigotmc.org/resources/placeholderapi.6245) installed

In the config, you have default values for materials and enchantments.
It is optional to assign specific points to specific materials.

**Example config**
```yml
item-default-value: 1.0
final-scale: 1.0
final-score-cap: 100

# --------------- enchantments ---------------
enchantment-default-value: 0.5
enchantment-level-scale: 1

materials:
  NETHERITE_HELMET: 6
  NETHERITE_CHESTPLATE: 6
  NETHERITE_LEGGINGS: 6
  NETHERITE_BOOTS: 6
```

**Config Options**

|Config Line Option|Description
|:-:|:---
|`item-default-value:`|Every item will default to this score value, unless the material has a specific value assigned to it
|`final-scale:`|After all values are added up, this value will be multiplied to it for the final return value
|`final-scope-cap:`|The maximum possible return value
|`enchantment-default-value:`|Each enchantment will default to this value, unless a specific value has been assigned to it
|`enchantment-level-scale:`|For every level of enchantment, this value will be added to it

**Commands**

|Command|Description
|:-:|:---
|`Calculate`|Calculates the score of your items and shows verbose information on how it calculates the result. Can run against other players
|`Info`|Shows information about ArmorPlaceholders
|`Reload`|Reloads the configuration
