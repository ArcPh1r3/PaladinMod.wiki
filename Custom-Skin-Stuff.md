[This mod](https://github.com/ArcPh1r3/PaladinMod/blob/master/PaladinSkinCompat/PaladinSkinPlugin.cs) is an example of how to add custom skin effects to any skin. 
- add paladin dll as a dependency in your csproj (download the latest build from thunderstore or [here](https://github.com/ArcPh1r3/PaladinMod/tree/master/Release/plugins))
  - that is, the csproj for the mod you are creating. if you don't know how to create a mod, [here](https://risk-of-thunder.github.io/R2Wiki/Mod-Creation/Getting-Started/First-Mod/)
- add `[BepInDependency("com.rob.Paladin", BepInDependency.DependencyFlags.HardDependency)]` to your plugin
- do as the mod do:
  - subscribe to `PaladinMod.Modules.Effects.OnRegisterEffects`
    - this ensures your addition happens after paladin's effects are loaded
  - create a new `PaladinMod.Modules.Effects.PaladinSkinInfo` and fill in the fields. hover over for tooltips
  - finally, call `PaladinMod.Modules.Effects.AddSkinInfo`

any questions reach out to `thetimesweeper` on discord, love ya
