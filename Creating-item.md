# Creating item

Item example:

```cs
public class ArmletOfMordiggian : Item
{
    public override string Name => "Armlet of Mordiggian";

    public override string Slug => "armlet_of_mordiggian";

    public override string Description => "Armlet of Mordiggian";

    public override string Lore => "Armlet of Mordiggian";

    public override Ability MainAbility { get; } = API.GetAbilityOrDefaultBySlug(Plugin.Instance.Config.Items["armlet_of_mordiggian"].Ability);

    public override IReadOnlyDictionary<StatisticsType, Value> Statistics { get; } = Plugin.Instance.Config.Items["armlet_of_mordiggian"].Statistics;

    public override int Cost => 500;

    public override int SellCost => 250;

    public ArmletOfMordiggian() { }

    protected ArmletOfMordiggian(Hero owner) : base(owner) { }

    public override Item Create(Hero owner)
    {
        return new ArmletOfMordiggian(owner);
    }
}
```

You may have noticed that items use abilities.

It is also very easy to add any statistics to the owner. Also in Value you can specify whether this number is a percentage of the maximum.
Exceptions:
Health and Mana regeneration takes a percentage of your maximum Health and Mana.

You can also add passive abilities, ingredients, items from this item, cost and other.

## IModifier
If you want your product to provide the following statistics:
* Evasion (IEvasonModifier),

* Negative armor (INegativeArmorModifier),

* Resistance (IResistanceModifier),

* Speed (ISpeedModifier),

* Blind (IBlindModifier),

* Armor (IArmorModifier),

* Accuracy (IAccuracyModifier).

You need to inherit from the interfaces I wrote next to the modifier.
You can also add them using statistics. But these modifiers work with effects (and possibly abilities in the future).
