The API allows you to access registered heroes, items, abilities, and also get them by name or slug. You can get a list of all heroes on the server. If you register your hero, item or ability, it will be used in player and admin commands.

Some cools things:

## Damage over time
Using:
```cs
DamageOverTime = new DamageOverTime(owner, 30, DamageType.Magical, -1, 1f, Attacker);
DamageOverTime.Run();
```
(-1 mean infinity).

Deals damage at interval

## Audio
Using:
```cs
Audio.Play(hero.Player.Position, SoundsPath + "\\activate.ogg", 75f, false, hero.Player);
```
Create an invisible NPC for the player, playing sound, disabling.
If the owner is non-null, the NPC will follow the player.

## Cooldowns
Using: 
```cs
Cooldowns.AddCooldown(ev.Hero.Player.Id, new CooldownInfo(Slug, (float)Values["cooldown"][Level]));
```

```cs
cooldown.Run();
```
```cs
if (cooldown != default && !cooldown.IsReady)
{
   response = $"Ability {Name} on cooldown. Left: {cooldown.Cooldown}";

   return false;
}
```

## Utils:
a lot of methods.

## Hero statistics
Contains all information about the player (Attributes, damage, etc.).




