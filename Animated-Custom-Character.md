# Introduction
Monster Train Modding API allows for the easy creation of Animated Custom Character, this guide will go over the following:
* Dragonbones Animation
* Unity Engine Asset Bundling for Monster Train
* Custom Character programming
## TLDR: Workflow
For those familiar with an aspect of this guide, this TLDR will provide you with a quick synopsis of the workflow
1. Open DragonBones and create an Animation, choosing the Animation name to be one of the following names: Idle, Attack, HitReact, Idle_Relentless, Spell, Death
2. Once you completed one or more animations, export for Spine 3.3
3. Import files into a Unity Project that contains the Spine.Unity Package 
4. Create an AssetBundle containing a SkeletonAnimation GameObject and a Sprite for representing the Character, move it to your plugin folder
5. Create a Project using MonsterTrainModdingAPI, create a CardDataBuilder and within the Card set up your Character
6. Set the SpriteBundleLoadingInfo to have your asset bundles name as its first parameter and your Sprite name as the second parameter, use the third parameter if you intend to have your asset bundle kept in a sub-folder of your plugin folder, do the same with SkeletonDataBundleLoadingInfo except with your SkeletonAnimation's name as the second parameter.
7. If you did everything right it should work!
# Full Walkthrough
## DragonBones
### Installation
To begin, you need to Install Dragon Bones Pro v5.6.3, which can currently be found at https://docs.egret.com/dragonbones/en/index.html

Earlier versions of Dragon Bones Pro also work, but v5.6.3 does not require registration in order for you to export, which can save time and headache.

Alternatively, you can purchase Spine Essential at http://esotericsoftware.com/ which offers a premium version of the Dragon Bones Pro Workflow with fewer bugs and fancier exports.
### Usage
For tutorials on the Usage of Dragon Bones Pro, Check out this video series: https://www.youtube.com/watch?v=GGD1jE2cpGM

Some Notes:
1. It is imperative that your Animation name is one of the Following: Idle, Attack, HitReact, Idle_Relentless, Spell, or Death. Your Animation will not play in-game if that is not one of your Animation names.

![Make Sure Its Named like this](https://i.imgur.com/nRVhSwt.png)

2. When you are ready to export, go under File > Export and make sure that the Type Dropdown is Spine, Data Version is 3.3 and Output Path is somewhere you can find your files

![The Following Settings Work](https://i.imgur.com/W51G1FH.png)

3. To make sure that the files will be able to properly be imported into unity, it is imperative that you alter the names and some text of the files outputted by Dragon Bones. Failure to do so may result in Spine.Unity being unable to recognize one of your files. If you are using Spine as your main tool, your export may automatically do these fixes.
* Rename the Atlas File exported by DragonBones to be [Name].atlas.txt, so that it is recognized as a text file rather than an atlas file
* Inside the [Name].json file after **"skeleton":{** add "**spine":"3.6.07-beta",**, so that your [Name].json file is recognized later by Unity as being a valid Skeleton JSON file.

![Should Look like this.](https://i.imgur.com/1n2htDE.png)

![Json File should look like this](https://i.imgur.com/rgHfigu.png)

## Unity Game Engine
### Unity Installation
In case you do not have the Unity Game Engine, it highly recommended to download the Unity Hub at https://unity3d.com/get-unity/download

Once you have Unity Hub, head over to https://unity3d.com/get-unity/download/archive and go under there 2018.X section and get the latest Edition of Unity 2018.4.X. Click on the Unity Hub button and you should get Unity 2018.4.X

Other Future Versions of Unity can also work, but 2018.4.X versions are recommended because it minimizes the possibility of bugs and/or glitches that can occur between your Assets and Monster Train.

### Spine for Unity Installation
Open up Unity Hub and create a New 2D Unity Project using your version of choice. 

Once your project has opened, we need to get to work on importing Spine for Unity. 

Luckily, the Installation is quite easy: just download one of the packages at http://esotericsoftware.com/spine-unity-download, I personally recommend Spine 3.7 found under older versions as it is likely to be the version used by Monster Train. 

Once you have the file, double click it and it should start installing into your open Unity Project.

### Setting up your project
Once Spine is installed, it is time to get your animations into Unity.
1. Create a New Folder with whatever name you want inside your Assets Folder, this is where we are going to put the Assets Created by our Export. (To Create a Folder, right-click inside your Assets Folder, selecting Create then Folder)
2. Inside your Folder, press Show In Explorer, this will open up your Explorer System, drag and drop your exports into your folder, then click back on unity.
3. If three news items appear, jump to step #4, else wise we need to create those Assets ourselves:
    * Right-Click inside your New Folder, Select Create then Material. Select your newly created a material and look for the Shader Drop-down, Select Spine, then Skeleton. Drag and Drop your Sprite into the Section marked as Main Texture.
    * Right-Click inside your New Folder, Select Create then Spine then Spine Atlas Asset, set materials to 1, dragging and dropping both your atlas.txt file and your material into their respective places.
    * Right-Click inside your New Folder, Select Create then Spine then SkeletonData Asset, set atlas assets size to be 1 and drag and drop the last remaining file of the three into the Skeleton JSON section and your Atlas Asset into the Atlas Asset Area. Set Scale to 0.01. If it worked Mix Settings, Preview, and other information should appear.
4. 

### Preparations for Bundling
