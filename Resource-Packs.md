## OptiFine Compatibility

Many resource packs depend on functionality that has historically been provided only by OptiFine. For these resource packs to work correctly with Sodium, some additional mods may need to be installed. For more information, see the [_Installation Guide_](https://github.com/CaffeineMC/sodium/wiki/Installation#resource-packs).

## Core Shaders

Minecraft's internal shaders are referred to as "Core Shaders" by the community. Some resource packs provide replacements for the game's internal shaders, which is not supported when using Sodium. You may receive an in-game warning when attempting to load these resource packs.

> [!NOTE] 
> Fun fact: The term "Core Shaders" is a misnomer that appeared because these shaders were used in the transition to  _OpenGL **Core**_, which required all usages of legacy fixed-function rendering code to be replaced with shaders. The most useful way to describe them would be as _internal shaders_, which is how they are referred to in the rest of this page.

While Mojang _technically_ allows resource packs to modify internal shaders, they have been very clear that doing so **unsupported and unstable.** This means the shader interface may change between updates _without_ there being a bump in the resource pack version, and that resource packs using core shaders could break suddenly with updates.

Because these internal shaders are, well, **internal** to the rendering implementation, it is generally not possible for any alternative renderer to provide compatibility with them. To be clear, the reason Sodium doesn't support replacing internal shaders is because doing so _is impossible._

Furthermore, this form of modification is **extremely limited** due to the lack a proper graphical pipeline. This means that implementing even the most trivial of graphical effects with a resource pack will result in a performance penalty. For example, changing the render layer of a block (so that a block which is normally opaque can be transparent) will **severely** damage your frame rate, because it replaces the shader for _all_ of the solid blocks, and [disables critical optimizations](https://www.khronos.org/opengl/wiki/Early_Fragment_Test) on the GPU.

### Alternatives

If you are using a resource pack that provides replacements for internal shaders and which does not work with Sodium, it may be possible to replace it with a well-supported, performant, and stable alternative instead:

- Disabling fog effects (see the [No Fog](https://modrinth.com/mod/no_fog) mod)
- Connected textures (see the [Continuity](https://modrinth.com/mod/continuity) mod)
- Increasing the brightness beyond >100% (see the [Gamma Utils](https://modrinth.com/mod/gamma-utils) mod)
- [And other Fabric Mods you can find on Modrinth.](https://modrinth.com/mods)
