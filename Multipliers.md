![](http://i.imgur.com/jxNdNDo.png)

Multipliers were added in version 1.4.1, they change how quick a players thirst goes down and they are completely configurable.

The current multipliers are:
Armor
Biome
Sprint
Day/Night
You can modify/disable any of those to you're liking, and allow the plugin to be as realistic as you want it to be. There is also more explanation in the configuration.

## Config:
`# ---------------Multipliers---------------
#
# BIOMES
# Desc: List all biomes you want to modify players thirst percent. Ex: desert.5 will make players thirst go down 5 seconds quicker
# Type: Formatted string array
# Default:
# DESERT.5
# HELL.10
Biomes:
- DESERT.5
- HELL.10
#
# ARMOR
# Desc: List all armor types you want to modify players thirst percent. Ex: leather.5 will make players thirst go down 5 seconds quicker in full leather armor
# Type: Formatted string array
# Default:
# LEATHER.5
# IRON_CHESTPLATE.10
Armor:
- LEATHER.5
- IRON_CHESTPLATE.10
#
# SPRINT
# Desc: How much quicker you want thirst to be removed when sprinting, put -1 to make no thirst removed.
# Type: Integer
# Default: -1
Sprint: -1
#
# DAY_MULTIPLIER
# Desc: How much quicker you want thirst to be removed when it is day, put 0 to make no thirst removed, put negative to make thirst take longer to be removed.
# Type: Integer
# Default: 0
DayMultiplier: 0
#
# NIGHT_MULTIPLIER
# Desc: How much quicker you want thirst to be removed when it is night, put 0 to make no thirst removed, put negative to make thirst take longer to be removed.
# Type: Integer
# Default: 0
NightMultiplier: 0`