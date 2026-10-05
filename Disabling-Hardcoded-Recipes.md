# Disabling Hardcoded Recipes

Although this mod allows players to add custom brewing recipes through datapacks, almost every brewing recipes are hardcoded directly into the game or by other mods. Unlike datapack recipes, hardcoded recipes cannot be overridden or removed through the standard datapack system.

This feature provides a way to disable those hardcoded recipes without modifying the original mod or using custom code.

A disable definition is represented by a `.json` file. The JSON structure contains a type field because brewing recipes are handled in two different ways internally:

- `potion_mix` — mixes a reagent with a potion and changes the potion's type.
- `item_convert` — converts the container or item while keeping its existing components.

This distinction allows the mod to identify the exact hardcoded recipe that should be disabled.
By usual, a recipe definition needs to specify its output, but these `.json` files are only used to identify which recipe should be disabled. Therefore, only the inputs are required.

# File Structure

A disable definition uses the following structure:
```json
{
    "type": "<disable_type>",
    "reagent": "<item>",
    "input": "<item_or_potion>"
}
```
---
## Potion Mix
Use `potion_mix` to disable a hardcoded potion brewing recipe.
### Format
```json
{
    "type": "potion_mix",
    "reagent": "<item>",
    "input": "<potion>"
}
```
| Field     | Description                             |
| --------- | --------------------------------------- |
| `type`    | Must be `potion_mix`                    |
| `reagent` | The item used as the brewing ingredient |
| `input`   | The potion affected by the recipe       |

### Example
The following example disabling the **8 Minutes Fire Resistance Potion** recipe:
```json
{
    "type": "potion_mix",
    "reagent": "minecraft:redstone",
    "input": "minecraft:fire_resistance"
}
```
---
## Item Convert

Use `item_convert` to disable a hardcoded recipe that converts one item into another while preserving its existing components.

### Format

```json
{
    "type": "item_convert",
    "reagent": "<item>",
    "input": "<item>"
}
```

### Fields

| Field     | Description                     |
| --------- | ------------------------------- |
| `type`    | Must be `item_convert`          |
| `reagent` | The item used as the ingredient |
| `input`   | The item being converted        |

### Example

The following example disables the way to brew **Splash Potion**:

```json
{
    "type": "item_convert",
    "reagent": "minecraft:gunpowder",
    "input": "minecraft:potion"
}
```
---
## Datapack Structure
Place your recipe files inside the appropriate recipe directory in your datapack:

```text
my_datapack/
├── pack.mcmeta
└── data/
    └── <namespace>/
        └── brewing_disable/
            └── <recipe_name>.json
```
For example:
```text
data/example/brewing_disable/fire_resistance.json
```