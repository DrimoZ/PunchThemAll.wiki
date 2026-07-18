# Examples

Copy any of these into `config/punchthemall/interactions/` (or a subfolder) and run `/reload`.
A full set of single-feature files lives in the repository:
[`configExamples/interactions/v2`](https://github.com/DrimoZ/PunchThemAll/tree/master/configExamples/interactions/v2).

New to authoring? Start with the [Getting Started](Getting-Started) guide.

## Flint from gravel (uses & damages a shovel)

```json
{
  "schema_version": 2,
  "type": "shift_left_click",
  "hand": { "hand": "main", "match": "#minecraft:shovels", "consume": { "mode": "durability" } },
  "target": { "kind": "block", "match": "minecraft:gravel" },
  "rewards": { "weighted": [
    { "match": "minecraft:flint", "weight": 25, "count": 1 },
    { "match": "minecraft:air",   "weight": 75 }
  ] }
}
```

## Seeds from a hoe swung in the air

```json
{
  "schema_version": 2,
  "type": "right_click",
  "hand": { "hand": "off", "match": "#minecraft:hoes", "consume": { "mode": "durability" } },
  "target": { "kind": "air" },
  "rewards": { "weighted": [
    { "match": "#forge:seeds", "weight": 10, "count": { "min": 3, "max": 10 } },
    { "match": "minecraft:air", "weight": 90 }
  ] }
}
```

## Furnace: pull charcoal while it is lit

```json
{
  "schema_version": 2,
  "type": "shift_right_click",
  "target": { "kind": "block", "match": "minecraft:furnace", "state": { "whitelist": { "lit": "true" } } },
  "rewards": { "weighted": [
    { "match": "minecraft:charcoal", "weight": 25, "count": { "min": 1, "max": 3 } },
    { "match": "minecraft:air",      "weight": 75 }
  ] }
}
```

## Night mining with guaranteed cobble, rolls and Fortune

```json
{
  "schema_version": 2,
  "type": "shift_left_click",
  "hand": { "hand": "main", "match": "#minecraft:pickaxes", "consume": { "mode": "durability" } },
  "target": { "kind": "block", "match": "minecraft:stone" },
  "rewards": {
    "rolls": 2,
    "guaranteed": [ { "match": "minecraft:cobblestone", "count": 1 } ],
    "weighted": [
      { "match": "minecraft:iron_nugget", "weight": 20, "count": { "min": 1, "max": 2 } },
      { "match": "minecraft:air", "weight": 80 }
    ],
    "fortune": { "enchant": "minecraft:fortune", "factor": 1.0 }
  },
  "effects": [ { "id": "minecraft:haste", "duration": 100, "chance": 0.25 } ],
  "conditions": { "time": "night", "y_range": [-64, 40], "light": { "max": 7 } }
}
```

## Matching item NBT with typed predicates

```json
{
  "schema_version": 2,
  "type": "right_click",
  "hand": {
    "hand": "any",
    "match": "#minecraft:hoes",
    "nbt_predicates": [
      { "path": "Damage", "int_range": [0, 500] },
      { "path": "Enchantments[].lvl", "int_range": [2, 7], "where": "{id:\"minecraft:unbreaking\"}" }
    ]
  },
  "rewards": { "weighted": [ { "match": "#forge:seeds", "weight": 10 }, { "match": "minecraft:air", "weight": 90 } ] }
}
```

---

See the [Interaction Format](Interaction-Format) reference for every available field, and the
[repository examples folder](https://github.com/DrimoZ/PunchThemAll/tree/master/configExamples/interactions/v2)
for one file per feature (target states, fluids, transformations, costs, all condition types, and more).
