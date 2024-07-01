## LWJGL Compatibility

Sodium [requires](https://github.com/CaffeineMC/sodium-fabric/issues/2561) the explicit version of LWJGL intended for your version of Minecraft. However, in some cases, third-party launchers may be using the incorrect version of LWJGL; you may have to manually fix this.

### MultiMC or Prism Launcher

This issue is usually caused when you change your Minecraft version after creating an instance. You should go back to the Versions tab, and change the LWJGL version to the version asked by your version of Sodium.

### Feather Client

It is currently not possible to solve this issue on Feather Client. It is recommended to use another client, such as Prism Launcher.