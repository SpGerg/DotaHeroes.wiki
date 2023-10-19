There are 3 types of abilities: switchable, passive, active.

Below are examples of 3 of these types.

Active:
```cs
public class Bulldoze : ActiveAbility, ILevelValues
{
    public override string Name => "Bulldoze";

    public override string Slug => "bulldoze";

    public override string Description => "Bulldoze";

    public override string Lore => "Bulldoze";

    public override AbilityType AbilityType => AbilityType.Active;

    public override TargetType TargetType => TargetType.None;

    public Dictionary<string, List<decimal>> Values { get; } = Plugin.Instance.Config.Abilites["bulldoze"].Values;

    public int MaxLevel { get; set; } = 4;
    public int MinLevel { get; set; } = 0;

    public IReadOnlyList<int> HeroLevelToLevelUp { get; } = Features.Utils.EmptyLevelsList;

    public static string SoundsPath = Plugin.Instance.SoundsPath + "\\spirit_breaker\\bulldoze";

    protected override bool Execute(Hero hero, ArraySegment<string> arguments, out string response)
    {
        var effect = new Effects.SpiritBreaker.Bulldoze(hero);
        effect.EffectResistance = Values["extra_effect_resistance"][Level];

        hero.EnableEffect(effect, (float)Values["duration"][Level]);

        Audio.Play(hero.Player.Position, SoundsPath + "\\activate.ogg", 75f, false, hero.Player);

        response = "Bulldoze has been activated.";
        return true;
    }
}
```

Toggle:
```cs
public class UnholyStrength : ToggleAbility
{
    public override string Name => "Unholy strength";

    public override string Slug => "unholy_strength";

    public override string Description => "Unholy strength";

    public override string Lore => "Unholy strength";

    public override AbilityType AbilityType => AbilityType.Toggle;

    public override TargetType TargetType => TargetType.None;

    private static readonly IReadOnlyDictionary<StatisticsType, Value> Values = new Dictionary<StatisticsType, Value>()
    {
        { StatisticsType.ExtraAttackDamage, new Value(35, false) },
        { StatisticsType.Strength, new Value(25, false) },
        { StatisticsType.Armor, new Value(4, false) }
    };

    public UnholyStrength() : base() { }

    public override bool Activate(Hero hero, ArraySegment<string> arguments, out string response)
    {
        hero.HeroStatistics.AddOrReduceStatistics(Values, false);

        Timing.RunCoroutine(DamageCoroutine(hero));

        response = "Armlet is enabled";
        return true;
    }

    public override bool Deactivate(Hero hero, ArraySegment<string> arguments, out string response)
    {
        hero.HeroStatistics.AddOrReduceStatistics(Values, true);

        Timing.RunCoroutine(DamageCoroutine(hero));

        response = "Armlet is disabled";
        return true;
    }

    private IEnumerator<float> DamageCoroutine(Hero hero)
    {
        yield return Timing.WaitForSeconds(1);

        while (IsActive)
        {
            hero.TakeDamage(hero, 45, DamageType.Pure, false);

            yield return Timing.WaitForSeconds(1);
        }
    }
}
```
(Yes this is armlet of Mordiggian ability.)

Passive:
```cs
```
