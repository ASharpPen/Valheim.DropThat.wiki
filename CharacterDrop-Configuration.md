CharacterDrop templates are managed through the `drop_that.character_drop.cfg` file. 

Templates are configured by creating sections as follows:

``` INI
[<PrefabName>]
# General template settings here
# ...

[<PrefabName>.<DropIndex>]
# Drop setting here
# ...
```

and then following that with a section for each individual drop.
```INI
[<PrefabName>.<DropIndex>]
```

## Example

``` INI
[Draugr.0]
PrefabName = Entrails
SetAmountMin = 1
SetAmountMax = 1
SetChanceToDrop = 1
SetDropOnePerPlayer = false
LevelMultiplier = true
SetScaleByLevel = true

[Draugr.1]
PrefabName = IronScrap
SetAmountMin = 1
SetAmountMax = 1
SetChanceToDrop = 1
SetDropOnePerPlayer = false
SetScaleByLevel = true

[Deer]
UseDropList = GenericDropsList123

[Deer.5]
PrefabName = Coins
SetAmountMin = 1
SetAmountMax = 100
SetChanceToDrop = 50
SetDropOnePerPlayer = false
SetScaleByLevel = false
ConditionMinLevel = 1
ConditionMaxLevel = 2
ConditionNotDay = true
ConditionNotNight = true
ConditionNotAfternoon = false
ConditionEnvironments = Misty
ConditionGlobalKeys = defeated_bonemass
ConditionBiomes = Blackforest, Meadows
```

## Config Options

| Setting | Type | Default | Example | Description |
| --- | --- | --- | --- | --- |
| UseDropList | string | | MyAmazingList | Name of a default list of drops to apply to the template |

## Config Drop Options


| Setting | Type | Default | Example | Description |
| --- | --- | --- | --- | --- |
