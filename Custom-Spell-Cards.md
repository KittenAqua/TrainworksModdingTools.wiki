# Custom Spell Cards

If you haven't yet, it's recommended that you at least read through the [Modifying an Existing Card](link) tutorial to familiarize yourself with how Monster Train handles cards.

In this tutorial, we'll be creating several spell cards of increasing complexity. For now we'll add them to Stygian. Once we finish the custom clan tutorial, we'll move them into that clan instead.

## Not Horn Break

The first spell we're going to make is Not Horn Break. It's a card that deals 5 damage and has the Piercing trait. It will also use fully custom (non-animated) art.

If you don't have them already, make sure to add using statements for `MonsterTrainModdingAPI.Builders` and `MonsterTrainModdingAPI.Constants`.

Let's set up the art now. Navigate to your plugin's folder (the one your dll gets copied to when you build), and create an "assets" folder in it. Then we need art to put in there. Fortunately for you, I've already taken the liberty of preparing some for us. No need to thank me. Download [this image](https://i.postimg.cc/7LvDPtyp/nothornbreak.png) and save it there.

That's not the only thing I've prepared for us, though! Going through this line-by-line's a bit hard to follow, so I'm just gonna drop the whole darn card on you, and explain it after. Here:

```
new CardDataBuilder
{
    CardID = TestPlugin.GUID + "_NotHornBreak",
    Name = "Not Horn Break",
    Description = "Deal [effect0.power] damage",
    Cost = 1,
    Rarity = CollectableRarity.Common,
    TargetsRoom = true,
    Targetless = false,
    ClanID = VanillaClanIDs.Stygian,
    AssetPath = "assets/nothornbreak.png",
    CardPoolIDs = new List<string> { VanillaCardPoolIDs.MegaPool },
    EffectBuilders = new List<CardEffectDataBuilder>
    {
        new CardEffectDataBuilder
        {
            EffectStateType = VanillaCardEffectTypes.CardEffectDamage,
            ParamInt = 5,
            TargetMode = TargetMode.DropTargetCharacter
        }
    },
    TraitBuilders = new List<CardTraitDataBuilder>
    {
        new CardTraitDataBuilder
        {
            TraitStateType = VanillaCardTraitTypes.CardTraitIgnoreArmor
        }
    },
}.BuildAndRegister();
```

This is very long and intimidating, but it's actually extremely simple. Promise. Let's go through one field at a time:

- `CardID`: The biggest gotcha here is that this **must be unique.** I recommend putting your mod GUID at the start of the ID. If you recall, we made constants for the GUID, name, and version when we first set up the project. This is the reason why.
- `Name`: Whatever you want. Note that it'll be the same in all languages. If you want to do localization, you should set `NameKey` instead. Find details on usage in the custom localization tutorial.
- `Description`: This is the card text, excluding traits like piercing (which add themselves). Note the `[effect0.power]`. This is how you get numbers to show up in your card description. Don't hardcode them! Get them from your effects instead. In this case, it'll get the power of the effect at index 0 in the card's effects list.
- `Cost`: The ember cost. Pretty self-explanatory.
- `Rarity`: Of particular note here is the Starter rarity. If a custom card is marked as starter rarity, it'll automatically be used for the clan's starter cards.
- `TargetsRoom` and `Targetless`: Values for these aren't always obvious. When in doubt, look up a card with a similar targeting mechanism in AssetStudio and copy it.
- `ClanID`: You can either get a vanilla clan ID from the API constants or use a custom one.
- `AssetPath`: This is the path relative to the location of your plugin dll. For cards, it sets the card art.
- `CardPoolIDs`: The card pools the card can appear in. For most spell cards, you'll want the MegaPool, which is the one used by the game for most things. Monster cards are a bit different - see the dedicated monster card tutorial for details.
- `EffectBuilders`: Just like how there's a CardDataBuilder to help build CardData, there are also CardEffectDataBuilders to help build CardEffectData. Card effects all use their parameters differently; some effects might not use `ParamInt`, for example. The best way to figure out how to make a given card effect is to look up a card with it in AssetStudio.
- `TraitBuilders`: Same as above.

Once all the appropriate fields are set, we need to do two things:

- Build the CardData.
- Register the CardData with the CustomCardManager. If we don't do this, the card won't show up anywhere.

You could do these two steps separately, but since doing them together is so common, builders that need to register content provide a `BuildAndRegister()` method that saves you the trouble.

If you haven't already, take a look at the [Using Harmony](https://github.com/KittenAqua/MonsterTrainModdingAPI/wiki/Using-Harmony) tutorial. The last patch in it shows all cards in the logbook, which is convenient for testing.  
If you boot up the game, go to the logbook, and search for Not Horn Break, you should see it doing exactly what we expect it to. If not, check the log for errors, and read over the previous steps again to make sure you've done everything properly. If you can't figure it out, ask in [the modding Discord](link) and we can help.

Now, this raises the question: how can I test to make sure my card works? Easiest way's with another Harmony patch.

```
[HarmonyPatch(typeof(SaveManager), "SetupRun")]
class AddCardToStartingDeckPatch
{
    static void Postfix(ref SaveManager __instance)
    {
        var data = TestPlugin.GUID + "_NotHornBreak";
        __instance.AddCardToDeck(CustomCardManager.GetCardDataByID(data));
    }
}
```

This will add the card to the starting deck for easy testing.

## Give Everyone Armor

Our next card will be named "Give Everyone Armor." This spell has the wholly unique effect of giving everyone on the current floor 2 Armor. It serves as an introduction to creating cards that apply status effects.

If you read through the [Modifying an Existing Card](https://github.com/KittenAqua/MonsterTrainModdingAPI/wiki/Modifying-an-Existing-Card) tutorial, you may remember how annoying it was to add Frostbite to an existing card. That's because we had to do it from scratch, without many of the nice facilities the framework provides. This time it'll be much more pleasant. As before, we'll jump right into the finished product:

```
new CardDataBuilder
{
    CardID = TestPlugin.GUID + "_GiveEveryoneArmor",
    Name = "Give Everyone Armor",
    Description = "Give everyone <nobr><b>Armor</b> <b>{[effect0.status0.power]}</b></nobr>.",
    Cost = 0,
    Rarity = CollectableRarity.Uncommon,
    TargetsRoom = true,
    Targetless = true,
    ClanID = VanillaClanIDs.Stygian,
    AssetPath = "assets/giveeveryonearmor.png",
    CardPoolIDs = new List<string> { VanillaCardPoolIDs.MegaPool },
    EffectBuilders = new List<CardEffectDataBuilder>
    {
        new CardEffectDataBuilder
        {
            EffectStateType = VanillaCardEffectTypes.CardEffectAddStatusEffect,
            TargetMode = TargetMode.Room,
            TargetTeamType = Team.Type.Monsters | Team.Type.Heroes,
            ParamStatusEffects = new StatusEffectStackData[]
            {
                new StatusEffectStackData()
                {
                    statusId = VanillaStatusEffectIDs.Armor,
                    count = 2
                }
            }
        }
    }
}.BuildAndRegister();
```

You'll note that not much is different from Not Horn Break. Let's discuss the things that are:

- 