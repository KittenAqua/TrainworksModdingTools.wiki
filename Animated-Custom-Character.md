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
## Full Walkthrough