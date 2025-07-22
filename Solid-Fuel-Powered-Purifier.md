# Overview

Fluid recipes that use a filter item to convert one fluid into another. Recipes are used by both the Solid Fuel Purifier and the Powered Purifier.

|    Parameter     |   Required   | Description                                                                                                                      |
|:----------------:|:------------:|:---------------------------------------------------------------------------------------------------------------------------------|
|   `inputFluid`   |   REQUIRED   | The input fluid to be converted.                                                                                                 |
|  `outputFluid`   |   REQUIRED   | The output fluid that will be generated.                                                                                         |
|   `filterItem`   | **OPTIONAL** | The filter ingredient for this recipe. If this item is damageable, it will be damaged instead of being consumed.                 |
| `recipeDuration` | **OPTIONAL** | The amount of time this recipe takes to complete. This value translates to how long it takes for the filter item to be consumed. |

---

## CraftTweaker
### Importing
```zenscript
import mods.survivaltools.Purifier;
```
### Adding Recipes
```zenscript
//mods.survivaltools.Purifier.addRecipe(ILiquidStack input, ILiquidStack output, @Optional IIngredient filter, @Optional int recipeDuration);
mods.survivaltools.Purifier.addRecipe(<liquid:water> * 1000, <liquid:purified_water> * 1000, <minecraft:paper>, 800);
mods.survivaltools.Purifier.addRecipe(<liquid:water> * 1000, <liquid:purified_water> * 1000, <minecraft:paper>);
mods.survivaltools.Purifier.addRecipe(<liquid:water> * 1000, <liquid:purified_water> * 1000);
```

### Removing Recipes
```zenscript
//mods.survivaltools.Purifier.removeByInput(ILiquidStack liquidStack);
mods.survivaltools.Purifier.removeByInput(<liquid:water>);
```
```zenscript
//mods.survivaltools.Purifier.removeByOutput(ILiquidStack outputFluid);
mods.survivaltools.Purifier.removeByOutput(<liquid:purified_water> * 1000);
```
```zenscript
//mods.survivaltools.Purifier.removeAll();
mods.survivaltools.Purifier.removeAll();
```

---

## GroovyScript
### Importing
```groovy
import mods.survivaltools.Purifier
```
### Adding Recipes
```groovy
//mods.survivaltools.Purifier.addRecipe(FluidStack input, FluidStack output, IIngredient filter, int recipeDuration)
mods.survivaltools.Purifier.addRecipe(fluid('water') * 1000, fluid('purified_water') * 1000, item('minecraft:paper'), 800)
```
```groovy
//mods.survivaltools.Purifier.addRecipe(FluidStack input, FluidStack output, IIngredient filter)
mods.survivaltools.Purifier.addRecipe(fluid('water') * 1000, fluid('purified_water') * 1000, item('minecraft:paper'))
```
```groovy
//mods.survivaltools.Purifier.addRecipe(FluidStack input, FluidStack output)
mods.survivaltools.Purifier.addRecipe(fluid('water') * 1000, fluid('purified_water') * 1000)
```

### Removing Recipes
```groovy
//mods.survivaltools.Purifier.removeByInput(Fluid input)
mods.survivaltools.Purifier.removeByInput(fluid('water').getFluid())
```
```groovy
//mods.survivaltools.Purifier.removeByOutput(FluidStack output)
mods.survivaltools.Purifier.removeByOutput(fluid('purified_water') * 1000)
```
```groovy
//mods.survivaltools.Purifier.removeAll()
mods.survivaltools.Purifier.removeAll()
```
