[This mod](https://github.com/ArcPh1r3/PaladinMod/blob/master/PaladinSkinCompat/PaladinSkinPlugin.cs) is an example of how to add custom skin effects to any skin. 

## Short Version (I am coding my own mod)
Skip below if you're using the skin builder

Set up your project:

0. add paladin dll as a dependency in your csproj (download the latest build from thunderstore or [here](https://github.com/ArcPh1r3/PaladinMod/tree/master/Release/plugins))
    - that is, the csproj for the mod you are creating. if you don't know how to create a mod, [here](https://risk-of-thunder.github.io/R2Wiki/Mod-Creation/Getting-Started/First-Mod/)

do as the mod do:

1. add `[BepInDependency("com.rob.Paladin", BepInDependency.DependencyFlags.HardDependency)]` to your plugin
1. have `using PaladinMod.Modules;`
1. subscribe to `PaladinMod.Modules.Effects.OnRegisterEffects`
   - this has to be done in your mod's awake function.
   - this ensures your addition happens after paladin's effects are loaded
1. create a new `PaladinMod.Modules.Effects.PaladinSkinInfo` and fill in the fields. 
   - head to the Options section at the bottom for more info
1. finally, call `PaladinMod.Modules.Effects.AddSkinInfo`

## Skin Builder Version (I don't know how to code)
In Unity:

0. Follow the skin builder tutorial and build your skin mod. Make sure it's all working and all that good stuff
0. Above your build button, uncheck the two boxes for Regenerate Code and Regenerate Assembly.  
![image](https://github.com/user-attachments/assets/79912b47-fa6d-4515-9841-3bc739dc03a3)
0. Get the latest paladin dll from [thunderstore](https://thunderstore.io/package/Paladin_Alliance/PaladinMod/) or [here](https://github.com/ArcPh1r3/PaladinMod/tree/master/Release/plugins), and put that anywhere in your project.
0. Navigate to your AssemblyDefinition. It is usually the same name as your Mod name, and it'll look like this in the inspector:  
![image](https://github.com/user-attachments/assets/19e46668-a4fc-4af0-9df9-0317171a7405) 
0. at the bottom, under Assembly References, click the + to add a new one. click the dropdown and add paladinmod.dll

Unity setup is done, now just add the code:

1. find your script file and double click it. in this example it is called `MyCoolPaladinSkinPlugin
3. at the very top, put `using PaladinMod.Modules;`
3. copy paste this above your `private void Start()`
    ```csharp
    private void Awake()
    {
        Effects.OnRegisterEffects += RegisterMySkinEffects;
    }
    private void RegisterMySkinEffects() 
    {
        Effects.PaladinSkinInfo myPaladinSkinInfo = new Effects.PaladinSkinInfo {
            skinNameToken = "COOLGUY_SKIN_MYCOOLPALADINSKIN_NAME",
            swingSoundString = "",
            isWeaponBlunt = false,
            passiveEffectType = PassiveEffect.SwordActiveEffectRed,
            hitEffectType = HitEffect.Red,
            //hitEffect = Assets.hitFXRed,
            swingEffectType = SwingEffect.Red,
            //swingEffect = Assets.swordSwingRed,,
            spinSlashEffectType = SpinSlashEffect.Red,
            //spinSlashEffect = Assets.spinningSlashFXRed
            empoweredSpinSlashEffectType = EmpwoeredSpinSlashEffect.Red,
            //empoweredSpinSlashEffect = Assets.spinningSlashEmpoweredFXRed,
            CSSEffect = PaladinCSSEffect.RED,
            eyeTrailColor = Color.red,
            swordBeamProjectileColor = Color.red,
        };

        Effects.AddSkinInfo(myPaladinSkinInfo);
    }
    ```
4. that should be it!

## Options

- `skinNameToken`:
    - look below for something like this:  
        ```csharp
        self.SetStringByToken("COOLGUY_SKIN_MYCOOLPALADINSKIN_NAME", "Cool Paladin Skin");
        ```  
    - the name token is the one in all caps.
- `passiveEffectType`, `hitEffectType`, `swingEffectType`, `spinSlashEffectType`, `empoweredSpinSlashEffectType`, `CSSEffect`: 
    - see all the options [here](https://github.com/ArcPh1r3/PaladinMod/blob/master/PaladinMod/Modules/Effects.cs) or let visual studio autocomplete for you
    - if you want to/want me to add more options just reach out
- `hitEffect`, `swingEffect`, `spinSlashEffect`, `empoweredSpinSlashEffect`:  
    - advanced. don't worry about these
    - If you know what you're doing, you can pass in completely custom effects here. they'll have to be loaded in awake tho. reach out if you want to/want me to add async support
- `eyeTrailColor`, `swordBeamProjectileColor`:  
    - these are Unity colors. you can try `Color.blue`, `Color.white`, or any color with 0-1 RGB values like this `new Color(0.5f, 0.5f, 0.5f)`
- `the rest`:
    - mouse over them for tooltips. if there are no tooltips let `thetimesweeper` know

any questions reach out to `thetimesweeper` on discord, love ya