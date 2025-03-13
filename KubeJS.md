# KubeJS recipes API

## Alloying

```javascript
event.recipes.ytech.alloying(output, input1, input2)
    .minTemp(1000)      // optional, default 1000
    .smeltingTime(200); // optional, default 200
```

## Block Hit

```javascript
event.recipes.ytech.block_hit(output, input, block);
```

## Drying

```javascript
event.recipes.ytech.drying(output, input)
    .dryingTime(200); // optional, default 1200
```

## Chopping

```javascript
event.recipes.ytech.chopping(output, input, tool)
    .hitCount(4); // optional, default 3
```

## Hammering

```javascript
event.recipes.ytech.hammering(output, input);
    .hitCount(4); // optional, default 3
    .tool(toolItem);
```

## Milling

```javascript
event.recipes.ytech.milling(output, input);
    .bonusChance(chance); // optional, default 0.5f
```

## Pottery

```javascript
event.recipes.ytech.pottery(output, clayCount);
```

## Smelting

```javascript
event.recipes.ytech.smelting(output, input)
    .inputCount(count)    // optional, default 1
    .mold(moldItem)       // optional, default empty
    .minTemp(temperature) // optional, default 1000
    .smeltingTime(time);  // optional, default 200
```

## Tanning

```javascript
event.recipes.ytech.tanning(output, input)
    .tool(toolItem)   // optional, default empty
    .hitCount(count); // optional, default 5
```

## Shapeless Crafting

- Same like vanilla shapeless, but damageable tools aren't consumed, but damaged

```javascript
event.recipes.ytech.remaining_shapeless_crafting(...)
```

- Same like vanilla shapeless, but damageable tools aren't consumed but damaged and parts are not consumed (item tag ytech:parts)

```javascript
event.recipes.ytech.remaining_part_shapeless_crafting(...)
```

## Shaped Crafting

- Same like vanilla shaped, but damageable tools aren't consumed, but damaged

```javascript
event.recipes.ytech.remaining_shaped_crafting(...)
```

## Workspace Crafting

- In-world crafting recipes in 3x3x3 grid

```javascript
event.recipes.ytech.workspace_crafting(
        output,  // crafting result
        tool,    // crafting tool
        pattern, // pattern of layers e.g.: {bottom: ['XXX','XXX','XXX'], middle: ['XXX','XXX','XXX'], top: ['XXX','XXX','XXX']}
        keys     // ingredient mapping e.g.: {X: 'minecraft:andesite'}
    );
```
or
```javascript
event.recipes.ytech.workspace_crafting(
        output,  // crafting result
        tool,    // crafting tool
        bottom,  // bottom layer pattern like for shaped crafting (['XXX','XXX','XXX'])
        middle,  // middle layer pattern like for shaped crafting (['XXX','XXX','XXX'])
        top,     // top layer pattern like for shaped crafting (['XXX','XXX','XXX'])
        keys     // ingredient mapping e.g.: {X: 'minecraft:andesite'}
    );
```