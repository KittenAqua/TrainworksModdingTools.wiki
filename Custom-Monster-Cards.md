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
    ClanID = "TestMod_TestClan",
    CardPoolIDs = new List<string> { VanillaCardPoolIDs.UnitsAllBanner },
    EffectBuilders = new List<CardEffectDataBuilder>
    {
        new CardEffectDataBuilder
        {
            EffectStateName = "CardEffectSpawnMonster",
            TargetMode = TargetMode.DropTargetCharacter,
            ParamCharacterDataBuilder = new CharacterDataBuilder
            {
                CharacterID = "TestMod_Character_BlueEyes",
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

- 
