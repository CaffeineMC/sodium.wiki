## Getting Started

Since Minecraft does not officially support modding, you must install a supported _mod loader_ before you can install any mods. Sodium supports many different mod loaders (depending on which version of Minecraft you are playing), but only one mod loader can be used at any given time.

- Fabric Loader (supported since Minecraft 1.15)
- Quilt Loader (supported since Minecraft 1.17)
- NeoForged (supported since Minecraft 1.21)

The following guides will walk you through installing the _Fabric Loader_ for your launcher of choice, which is our recommendation for players that are just getting started with Minecraft modding. Fabric Loader is very minimal out of the box and does not change Minecraft's gameplay or behavior in any manner.

> [!NOTE]
> These guides are written by the _Fabric Loader team_ (an independent group of volunteers), and clicking the links below will redirect you to their official website. If you have problems with the instructions and need help, please join our [Discord server](https://caffeinemc.net/discord) for volunteer assistance.

For detailed instructions on how to install the Fabric Loader, select the launcher you are using below.

- [Modrinth Launcher](https://wiki.fabricmc.net/player:tutorials:third-party:modrinth) (third-party; recommended)
- [Prism Launcher](https://wiki.fabricmc.net/player:tutorials:third-party:prism) (third-party; recommended)
- [Official Minecraft Launcher](https://docs.fabricmc.net/players/installing-fabric) (for players who cannot use third-party launchers)

We only provide official support for the launchers mentioned above. If your launcher is not listed here, consider switching to a [recommended third-party launcher](https://github.com/CaffeineMC/sodium/wiki/Supported-Launchers) for the best experience.

## Next Steps (optional)

### Installing Additional Language Support

Currently, Sodium does not provide support for languages other than English. You can install a [resource pack](https://modrinth.com/resourcepack/translations-for-sodium) to add support for 45+ spoken languages, including Spanish, Russian, Chinese, and many more. We intend to improve language support in a future version of Sodium.
 
### Installing Additional Mods

Many players will want to install additional third-party mods to further enhance their experience. This list is provided as a helpful starting point for players wanting to get their feet wet, but is not a comprehensive list. You can find more mods-- many of which are compatible with Sodium-- on [Modrinth](https://modrinth.com/mods).

> [!NOTE]
>
> There is a difference between the _Fabric Loader_ (what loads your mods) and the _Fabric APIs_ (what people build their mods on top of.) Because of this, most of the mods mentioned here will require that you also install the [Fabric API](https://modrinth.com/mod/fabric-api) to your mods folder.
>
> Additionally, **if you are using Minecraft 1.20 or older and intend to use other Fabric mods**, you should make sure that you install the [Indium mod](https://modrinth.com/mod/indium), which provides necessary functionality needed for compatibility with many other mods.
> 

#### Shader Packs

You can install the [Iris Shaders](https://modrinth.com/mod/iris) mod, which builds on top of Sodium's great performance to provide support for _OptiFine-style shader packs_. If this is your first time using shader packs, consider looking at [Modrinth's website](https://modrinth.com/shaders) for compatible options.

> [!WARNING]
> Shader packs are typically very resource demanding, requiring a powerful computer for good performance. You may need to reduce your render distance and use a lower-quality graphical preset for a good experience. 

#### Resource Packs 

These mods allow many resource packs (which have historically required the use of OptiFine) to work properly with Sodium. If you find that some of your resource packs are not working correctly, you may need to install one or more of these mods.

- [Entity Texture Features](https://modrinth.com/mod/entitytexturefeatures) -- adds support for OptiFine's Entity Texture Features (ETF).
- [Entity Model Features](https://modrinth.com/mod/entity-model-features) -- adds support for OptiFine's Custom Entity Models (CEM).
- [Continuity](https://modrinth.com/mod/continuity) -- adds support for OptiFine's Connected Textures Format (CTM).
- [CIT Resewn](https://modrinth.com/mod/cit-resewn) -- adds support for OptiFine's Custom Item Textures (CIT).
- [Polytone](https://modrinth.com/mod/polytone) -- adds support for OptiFine's custom lightmap, colormap, and soundmap functionality. 
- [LambBetterGrass](https://modrinth.com/mod/lambdabettergrass) -- implements a richer version of OptiFine's "Better Grass" feature, and provides backwards compatibility for resource packs that use it.
- [LambDynamicLights](https://modrinth.com/mod/lambdabettergrass) -- implements a richer version of OptiFine's "Dynamic Lighting" feature, which allows players and mobs that hold light-emitting items to illuminate the world in real-time.

---

## Need help?

Many issues with Sodium are caused by out-of-date, incompatible, or broken graphics drivers. Most often, these problems can be resolved by simply [updating your graphics drivers](https://github.com/CaffeineMC/sodium-fabric/wiki/Driver-Compatibility) to the latest version, which is easy and free.

If you are still having issues, feel free to ask for help on our [Discord server](https://caffeinemc.net/discord).
