Welcome to Monster Train modding!

## Playing Mods

To install and play modded content in Monster Train, you will need to first install [BepInEx](https://github.com/BepInEx/BepInEx/releases), which allows mods (known as plugins) to load with the game.

1. On the releases page of the BepInEx repo, download either of the two zipped BepInEx folders, depending on what type of computer you have. If you don't know, you probably just want to download the x64 (64 bit) version. Either way, make sure you have the right file, or BepInEx will not install correctly.
2.  Now you want to extract the contents of the zip file you downloaded into the Monster Train game directory. By default, this can be found at the path below, or you can find the exact path to the game's directory through the game properties menu in Steam.
```
C:\Program Files (x86)\Steam\steamapps\common\Monster Train
```
3. The BepInEx folder and the MonsterTrain_Data folder should be on the same level. You should also see files called ```winhttp.dll``` and `doorstop_config`. If you see any files called ```version.dll```, delete them. You can also safely delete both the zip folder you downloaded from BepInEx and any other files BepInEx has extracted (such as ```changelog.txt```).
4. Launch Monster Train normally through Steam. This will allow BepInEx to fully install itself and generate all the necessary subfolders. If you go back to the game directory and look under the BepInEx folder, you should now see more folders than just 'core'. You should also see cache, config, plugins, and some other folders. If you do not see anything generated here, you may have downloaded the wrong zip from the BepInEx repo.
5. Now BepInEx is fully installed and you are ready to start downloading and playing mods!

## Installing Mods

1. To install a mod, you need to download the .dll file that corresponds with the mod you want. Usually this file can be found on the releases tab of a mod's github repo, or perhaps in the repo itself.
2. Once you have the .dll file, simply place it inside the folder at this path: 
```
C:\Program Files (x86)\Steam\steamapps\common\Monster Train\BepInEx\plugins
```
3. If you wish, you can nest plugins inside subfolders inside this plugins directory, BepInEx will still find and load all appropriate .dll files in this folder. For example, you could install a mod properly like this: 
```
C:\Program Files (x86)\Steam\steamapps\common\Monster Train\BepInEx\plugins\Nyoxide\SomeMod.dll
```
4. That's it! The mod you downloaded should now run when you launch Monster Train through Steam!

## Configuring Mods

Some mods may include the ability to change some settings before you load the game. For example, the Moneybags mod allows you to change how much gold each run will start with. To configure mods, follow these steps.

1. You must run Monster Train at least once with the mod you want to configure installed. This will generate the config file for you to edit.
2. Look in the folder ```C:\Program Files (x86)\Steam\steamapps\common\Monster Train\BepInEx\config``` and there should be a file in there that matches the name of the mod you wish to configure.
3. Open up this file with your favorite text editor and simply modify the provided values to change the behavior of the mod.
4. That's it! Load up Monster Train normally to see your changes take effect.

## Writing Mods

You must install BepInEx to develop plugins for Monster Train. Refer to the above instructions for 'Playing Mods' for a walkthrough on how to install BepInEx for Monster Train.

You should also install [the Monster Train Modding API plugin](https://github.com/KittenAqua/MonsterTrainModdingAPI/releases) by putting it in your BepInEx/plugins folder, and reference it from your project.

It is recommended that during the installation of BepInEx, you enable the BepInEx debug console. To do this, head to BepInEx's config folder and edit the BepInEx config file there. Set the logging console to enabled, and you should see it start up with the game when you launch through Steam.

Now you can create a new Visual Studio project, or use the sample project in this repo as a base. If you make your own, select "Class Library (.NET Standard)" as the project template. If you use this project as a base, clone it into the game's root folder. Once open, you should add the following references to your project:

In BepInEx/core:
```	
- BepInEx.dll
- BepInEx.Harmony.dll
- 0Harmony.dll
```	
In MonsterTrain_Data/Managed:
```	
- Assembly-CSharp.dll
- Unity.Addressables.dll
- UnityEngine.AssetBundleModule.dll
- UnityEngine.CoreModule.dll
- UnityEngine.dll
- UnityEngine.UI.dll
```

```NOTE: If you intend to upload your project to Github, be sure NOT to check these files into git, as some contain the source code of game, and it would be best not to distribute them.```

Build the project and put your mod's .dll in BepInEx's plugins folder. The .dll can be in a subfolder of the plugins folder; as long as it's somewhere in there, BepInEx will find it, and it will load automatically when you run the game. You can configure the Visual Studio project to automatically put your .dll in the plugins folder on build through the project properties.

Note that the annotations on classes in the sample project are meaningful; if you do not provide them, your plugin will not work. If in doubt, use the sample project in this repo as a base.

Currently it seems as though [Harmony](https://harmony.pardeike.net/index.html) will be the centerpiece of the modding scene. You can reference the documentation for it [here](https://harmony.pardeike.net/articles/intro.html). Note that Harmony is included with BepInEx; there is no need to download it yourself.

Harmony allows you to inject code just about anywhere in the Monster Train codebase. The best way to find where you want to inject code is by decompiling the Assembly-CSharp.dll in MonsterTrain_Data/Managed and looking through the codebase for the appropriate method. Popular tools for doing this:
- [dotPeek](https://www.jetbrains.com/decompiler/)
- [dnSpy](https://github.com/0xd4d/dnSpy/releases)
- [ILSpy](https://github.com/icsharpcode/ILSpy/releases)