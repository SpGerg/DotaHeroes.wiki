# Changing values and commands

All items, heroes, abilities take values ​​from the config and you can easily change them.

Example:
```
{ "meat_hook", new AbilitySerializable(
  new Dictionary<string, List<decimal>>
  {
    { "damage", new List<decimal> { 120, 180, 210, 240 } },
    { "mana_cost", new List<decimal> { 120, 130, 140, 150 } },
    { "cooldown", new List<decimal> { 12, 11, 9, 8 } },
    { "cast_range", new List<decimal> { 20, 30, 40, 50 } }
  }
)
}
```

Values ​​are taken from level one to level N.

You can also see other values ​​in the config.

You can change heroes have abilities, attributes, etc.

# Admin commands (/hero_admin)

## hero_dummy

Creates an NPC with a hero

## info

Get info about hero

## set_hero

Set player hero

## statistics

Add statistics to player.

You can learn how to use a commands by writing the command without arguments.
