If after reading you still have questions, you can see how this is works in the project, or write to me spgerg (discord).

# Creating own hero
```cs
public class Example: Hero
{
    public override string HeroName => "Pudge";

    public override string Slug => "pudge";

    public override List<Ability> Abilities { get; } = Ability.ToAbilitiesFromStringList(Plugin.Instance.Config.Heroes["pudge"].Abilties);

    public override HeroClassType HeroClassType { get; set; } = Plugin.Instance.Config.Heroes["pudge"].HeroClassType;

    public Pudge() : base()
    {
        SideType = SideType.Dire;

        Abilities = Ability.ToAbilitiesFromStringList(this, Plugin.Instance.Config.Heroes[Slug].Abilties);

        HeroStatistics = new HeroStatistics(Plugin.Instance.Config.Heroes[Slug].DefaultHeroStatistics.ToHeroStatistics(this), this);
    }

    protected Pudge(Player player, SideType sideType) : base(player, sideType)
    {
        Abilities = Ability.ToAbilitiesFromStringList(this, Plugin.Instance.Config.Heroes[Slug].Abilties);

        HeroStatistics = new HeroStatistics(Plugin.Instance.Config.Heroes[Slug].DefaultHeroStatistics.ToHeroStatistics(this), this);
    }

    public override Hero Create(Player player, SideType sideType)
    {
        return new Pudge(player, sideType);
    }
}
```

This is example of hero.
In this example im getting all values from config.

In hero class you can also override:

* Model
* ChangeRoles


Below is a list of all significant fields and their description:
* HeroStateType

This has only 2 state (None, Casting).
When hero casting he cant attacking and use abilties.

* ProjectileFollow

It is list of all projectiles that follow the player.

* HeroController

This component exists in the player gameobject and stores the hero.

I won't talk about methods; their names make it clear (they also have a description).

If you need to set the player's hero, you can use the SetHero extension.
Example:
```cs
var hero = API.API.GetRegisteredHeroes().GetRandomValue().Value;

player.SetHero(hero);
```

And also remove:
```cs
player.RemoveHero();
```

