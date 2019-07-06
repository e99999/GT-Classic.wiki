GT Classic has support for CraftTweaker adding and removing, here some examples:

***
## Industrial Centrifuge

### Class

```java
import mods.gtclassic.IndustrialCentrifuge;
```

### Method

```java
/*
 * Arguments: output, input1, input2, totalEu
 *   - IItemStack[] output
 *   - IIngredient input1
 *   - IIngredient input2    - Can be omitted
 *   - int totalEu           - Can be omitted-will default to 3200 if so. Also must be greater then 0
 */
IndustrialCentrifuge.addRecipe([<minecraft:diamond_block>, <minecraft:diamond>], <minecraft:dirt> * 64, <minecraft:grass> * 64, 6400);
IndustrialCentrifuge.addRecipe([<minecraft:diamond_block>, <minecraft:diamond>], <minecraft:dirt> * 64, 6400);
```

```java
/*
 * Adds Recipe that takes empty glass tubes as the second input.
 * Arguments: output, input1, cells, totalEu
 *   - IItemStack[] output
 *   - IIngredient input1
 *   - int cells             - Must be greater then 0.
 *   - int totalEu           - Can be omitted-will default to 3200 if so. Also must be greater then 0
 */
IndustrialCentrifuge.addCellRecipe([<minecraft:diamond_block>, <minecraft:diamond>], <minecraft:dirt> * 64, 6400);
IndustrialCentrifuge.addCellRecipe([<minecraft:diamond_block>, <minecraft:diamond>], <minecraft:dirt> * 64);
```
***
## Blast Furnace

### Class

```java
import mods.gtclassic.BlastFurnace;
```

### Method

```java
/*
 * Arguments: output, input1, input2, totalEu
 *   - IItemStack[] output
 *   - IIngredient[] input1  - Must not have any more then 4 inputs.
 *   - int totalEu           - Can be omitted-will default to 12000 if so. Also must be greater then 0
 */
BlastFurnace.addRecipe([<minecraft:stone:2>, <minecraft:stone:4>], [<minecraft:stone:1>, <minecraft:stone:3>, <minecraft:stone>], 36000);
BlastFurnace.addRecipe([<minecraft:stone:2>, <minecraft:stone:4>], [<minecraft:stone:1>, <minecraft:stone:3>, <minecraft:stone>]);
```
***
## Fusion Reactor

### Class

```java
import mods.gtclassic.FusionComputer;
```

### Method

```java
/*
 * Arguments: output, input1, input2, totalEu
 *   - IItemStack output
 *   - IIngredient input1
 *   - IIngredient input2    
 *   - int totalEu           - Must be greater then 0.
 */
IndustrialCentrifuge.addRecipe(<minecraft:diamond>, <minecraft:dirt> * 64, <minecraft:grass> * 64, 640000);
```
***
## Matter Fabricator

### Class

```java
import mods.gtclassic.MatterFab;
```

### Method

```java
/*
 * Arguments: oinput, amplifier
 *   - IIngredient input   
 *   - int amplifier       - This value represents the Eu cost to consume the input, as well as its value as an amplifier
 */
MatterFab.addRecipe(<minecraft:diamond>, 640000);
```
***
