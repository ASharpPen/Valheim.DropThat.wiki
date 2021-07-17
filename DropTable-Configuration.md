DropTable templates are managed through the `drop_that.drop_table.cfg` file.

Generally, most non-creatures use the DropTable system for their loot tables. These includes trees, chests and various creature outliers such as birds.

DropTable's are fundamentally different than `CharacterDrop`.
Instead of each drop rolling chance and amount, the drops have weight, and the table will pick from its drops a random number of times. Meaning a drop can be selected multiple times.
If the drop has a stack-size as well, then that will be applied after the drop has been selected.

Process:
- Chance is rolled for any drops from table at all
- A random number `x` is selected, between min and max drops for the table.
- For `x` times:
	- A drop from the table is randomly selected. The randomness is affected by the weight of the drop.
	- If table was set to "SetDropOnlyOnce=true", the selected drop is removed from the table for the remaining rolls.

Templates are configured by creating sections as follows:

```INI
[<EntityName>]
# General drop table template settings here
# ... 

[<EntityName>.<DropIndex>]
# Individual drop settings here
# ...
```

`EntityName` is the name of the entity to modify, and the `DropIndex` is a value from 0 and up, which indicates where to place the drop in the loot table. If an index matches an existing one, it will override that entry. This is how existing drops can be replaced on an individual level.

Eg. If you only want to modify the resin drop when modifying a beech, you don't need to specify all of the drops, but just add a section `[Beech1.1]`

Note, that due to how the configs and the DropTable works, you will always need to specify the main settings in `[<EntityName>]`.

## Example

```INI
[FirTree_log]
SetDropChance=100
SetDropOnlyOnce=true
SetDropMin=1
SetDropMax=3

[FirTree_log.3]
PrefabName=RawMeat
SetTemplateWeight=1
SetAmountMin=10
SetAmountMax=20

[TreasureChest_forestcrypt]
SetDropChance=100
SetDropOnlyOnce=True
SetDropMin=3
SetDropMax=8

[TreasureChest_forestcrypt.0]
PrefabName=ArmorLeatherLegs
SetTemplateWeight=0.1
ConditionBiomes=BlackForest
ConditionDistanceToCenterMin = 3000

[TreasureChest_forestcrypt.0.EpicLoot]
RarityWeightUnique = 1
UniqueIDs = HeimdallLegs
```