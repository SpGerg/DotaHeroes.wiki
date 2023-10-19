# Creating effect

Effect example:
```cs
public class FleshHeapShield : Effect, IDamageBlock, IEffectDuration
{
    public override string Name => "Flesh heap shield";

    public override string Description { get; protected set; } = "Your blocking damage";

    public override EffectClassType EffectClassType => EffectClassType.Positive;

    public override DispelType DispelType { get; set; } = DispelType.None;

    public int DamageBlock { get; set; }

    public IReadOnlyList<DamageType> DamageTypesToBlock => new List<DamageType>() { DamageType.None };

    public float Duration { get; set; } = 7;

    public FleshHeapShield() : base() { }

    public FleshHeapShield(Hero owner) : base(owner) { }
}
```

If you need effect duration you need inherit from IEffectDuration.
And enabling effect like this:
```cs
var effect = new Effects.SpiritBreaker.Bulldoze(hero);
effect.EffectResistance = Values["extra_effect_resistance"][Level];

hero.EnableEffect(effect, (float)Values["duration"][Level]);
```
You can set duration (or second argument) and other values before enabling.

And also you can damage block interface.