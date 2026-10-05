>Custom brewing recipes can be added through a datapack.
---
## Recipe Format
A basic brewing recipe looks like this:
```json
{
    "type": "msg:brewing",
    "reagent": [
        {
            "id": "minecraft:rotten_flesh",
            "components": {},
            "count": 1
        }
    ],
    "input": {
        "id": "minecraft:bowl",
        "components": {}
    },
    "output": {
        "id": "minecraft:zombie_head",
        "components": {},
        "count": 1
    }
}
```
---
## Recipe Properties

**Note**: For version 0.1.0, `reagent` was named `ingredient` and `output` was named `result` instead.

| Property     | Type       | Required | Description                                |
| ------------ | ---------- | :------: | ------------------------------------------ |
| `type`       | String     |    Yes   | Must be `msg:brewing`.                     |
| `reagent` | Item Array |    Yes   | The items required as brewing ingredients. |
| `input`      | Item       |    Yes   | The item used as the base for the recipe.  |
| `output`     | Item       |    Yes   | The item produced by the recipe.           |

## Item Properties

Both `ingredient` and `result` support the following properties:

| Property     | Type    | Required | Description                                    |
| ------------ | ------- | :------: | ---------------------------------------------- |
| `id`         | String  |    Yes   | The item ID, such as `minecraft:rotten_flesh`. |
| `components` | Object  |    No    | The item's components.                         |
| `count`      | Integer |    No    | The number of items.                           |

The `input` item supports:

| Property     | Type   | Required | Description            |
| ------------ | ------ | :------: | ---------------------- |
| `id`         | String |    Yes   | The item ID.           |
| `components` | Object |    No    | The item's components. |

> **Note:** `count` is not supported for `input`.
---
## Example
### Minimal Recipe
`components` and `count` are optional and can be omitted when they are not needed.
```json
{
    "type": "msg:brewing",
    "reagent": [
        {
            "id": "minecraft:rotten_flesh"
        }
    ],
    "input": {
        "id": "minecraft:bowl"
    },
    "output": {
        "id": "minecraft:zombie_head"
    }
}
```
### Multiple Ingredients
The `ingredient` property is an array, allowing multiple ingredients to be specified.

```json
{
    "type": "msg:brewing",
    "reagent": [
        {
            "id": "minecraft:rotten_flesh",
            "count": 1
        },
        {
            "id": "minecraft:bone",
            "count": 1
        }
    ],
    "input": {
        "id": "minecraft:bowl"
    },
    "output": {
        "id": "minecraft:zombie_head"
    }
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
        └── recipe/
            └── <recipe_name>.json
```
For example:
```text
data/example/recipe/zombie_head.json
```