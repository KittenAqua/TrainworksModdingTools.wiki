# Custom Monster Cards

For many of you, this is probably the exciting part. In fact, it may be so exciting that you skipped right over [the previous tutorial about spell cards.](https://github.com/KittenAqua/MonsterTrainModdingAPI/wiki/Custom-Spell-Cards) Don't do that. Monster cards are actually just spell cards that summon monsters, and I'm not going to repeat things that were already covered there, so go back and read it over.

Once you've done that, you can move onto the next section where we'll discuss our first monster card, a true classic.

## Blue-Eyes White Dragon

Download the card art [here,](https://i.postimg.cc/18t1n9k9/blueeyes.png) then download the monster art [here.](https://i.postimg.cc/5XRd8hJ8/blueeyes-character.png) They're both static images. Animated characters are much more complicated, so they're covered in their own dedicated tutorial.

```
new CardDataBuilder
{
    CardID = ID,
    Name = "Blue-Eyes White Dragon",
    Cost = 3,
    CardType = CardType.Monster,
    Rarity = CollectableRarity.Rare,
    TargetsRoom = true,
    Targetless = false,
    AssetPath = "assets/blueeyes.png",
    ClanID = VanillaClanIDs.Stygian,
    CardPoolIDs = new List<string> { VanillaCardPoolIDs.UnitsAllBanner },
    EffectBuilders = new List<CardEffectDataBuilder>
    {
        new CardEffectDataBuilder
        {
            EffectStateName = "CardEffectSpawnMonster",
            TargetMode = TargetMode.DropTargetCharacter,
            ParamCharacterDataBuilder = new CharacterDataBuilder
            {
                CharacterID = TestPlugin.GUID + "_BlueEyesCharacter",
                Name = "Blue-Eyes White Dragon",
                Size = 5,
                Health = 2500,
                AttackDamage = 3000,
                AssetPath = "assets/blueeyes_character.png"
            }
        }
    }
}.BuildAndRegister();
```

Much of what's here is either the same as it was for spell cards or fairly self-explanatory.

- `CardType`: If you want this to be a monster card, you have to set this to `CardType.Monster`. Don't forget!
- `CardPoolIDs`: Unlike spell cards which are usually just stuffed into the MegaPool, monsters go into banner pools. For now we'll put it into the UnitsAllBanner pool, but normally you'd put it into your clan's banner pool.
- `EffectStateName`: Notice how this is CardEffectSpawnMonster. All monster cards have this effect in common.
- `TargetMode`: Again, all monster cards will use DropTargetCharacter.
- `ParamCharacterDataBuilder`: This is the actual character data that the monster card will summon. If you'd rather you can make the character first in a separate step then set `ParamCharacterData` directly instead.
- `CharacterID`: As with CardID, this must be unique.
- `Name`: As with the card, setting the Name field will set it for all languages. If you want your mod to support localization, you'll want to use NameKey, which is covered in the custom localization tutorial.
- `Size`: The capacity you need available in the room you want to summon the monster in.
- `Health`: Its health stat.
- `AttackDamage`: Its attack stat.
- `AssetPath`: As with cards, this should be the path relative to your plugin dll. This will be the monster's art (which is distinct from the card's art, which we used up above).

Add the card to your starting deck and hop ingame to ensure that it works as expected. Congratulations! You've made your first monster card. It's agonizingly boring, so let's make another one with a bit more spice to it.