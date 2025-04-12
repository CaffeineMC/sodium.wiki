Many issues with Sodium are caused by out-of-date, incompatible, or broken graphics drivers. This page contains a list of known graphics cards with broken drivers, along with how you can fix compatibility issues with them. As per usual, most things can be fixed simply by _upgrading your graphics drivers,_ which is free and easy.


> [!IMPORTANT]
> You should **NEVER** use _Windows Update_ or _Device Manager_ to search for updated graphics drivers. This includes any other "utility" that offers to install the drivers for you (such as Intel's Driver Support Assistant). You should **ALWAYS** download the drivers for your hardware from the original manufacturer's website ([NVIDIA](https://www.nvidia.com/download/index.aspx), [AMD](https://www.amd.com/en/support), [Intel](https://www.intel.com/content/www/us/en/download-center/home.html)). 

## [NVIDIA GPUs](#nvidia-gpus)

Some older versions of the NVIDIA Graphics Driver are known to not work correctly with Sodium. You must [update your graphics drivers](https://www.nvidia.com/download/index.aspx) to version 536.23 (or newer) in order to solve this problem. The game will refuse to launch if you have an older version installed, and this check cannot be disabled.

#### Minecraft 1.19 and older

The latest versions of the NVIDIA graphics driver will forcefully enable a software hack called "Threaded Optimizations" when it detects Minecraft. Despite the name, these optimizations only cause severe performance issues and crashes when Sodium is installed. Even when they work correctly (which is rare), they do not improve performance.

To workaround the problem, you must modify your launcher and/or system configuration to prevent the NVIDIA drivers from detecting the presence of Minecraft. Because of how the detection logic varies between Windows and Linux, the steps are slightly different between the two operating systems.

#### [Minecraft 1.19 and older - For Windows computers](#nvidia-threaded-optimizations-windows)

The only solution is to use a third-party launcher which is known to not be detected by the drivers (such as [Prism Launcher](https://prismlauncher.org/), which we strongly recommend).

> [!WARNING]
> **Using either the official Minecraft launcher or the CurseForge launcher will not work!** There is a very low chance that launchers besides Prism Launcher will work correctly, because most launchers will purposefully announce that they are, in fact, running Minecraft.

#### [Minecraft 1.19 and older - For GNU/Linux computers](#nvidia-threaded-optimizations-linux)

You must set the environment variable `__GL_THREADED_OPTIMIZATIONS` to `0` in order to workaround the problem on Linux systems.

**If you are using [Prism Launcher](https://prismlauncher.org/),** then you can do this simply by modifying the "Environment Variables" options under your instance's settings.

Otherwise, the [Arch Linux wiki](https://wiki.archlinux.org/title/Environment_variables) provides a general overview of how you can do this, but the exact steps you should take will depend on how your launcher was installed, and the Linux distribution you are using. Note that you should configure this environment variable *only for Minecraft*, and not globally.

---

## [AMD GPUs](#amd-gpus)

#### [Terascale 2 - Radeon HD 5000/6000 Series (Windows only)](#windows-amd-terascale2)

Older versions of Sodium do not work correctly on these graphics cards, resulting in an empty world where
no chunks or blocks are rendered. You must upgrade to Sodium 0.4.10 or newer to resolve the problem.

For more information, see the GitHub issue found [here](https://github.com/CaffeineMC/sodium-fabric/issues/1646).

#### [GCN 5th Generation - Radeon RX Vega 56/64 (Linux only)](#linux-amd-vega)

Some older versions of Mesa (v23.1.1 through v24.0.3) have bugs which cause the game to not render correctly and sometimes even crash the entire system. Mesa v24.0.4 fixes the regression and allows for normal functioning again. You may need to update your system to get the latest versions of Mesa.

For more information on this problem, please see the [GitHub issue](https://github.com/CaffeineMC/sodium-fabric/issues/1792).

---

## [Intel GPUs](#intel-gpus)

> [!NOTE]
> You may not recognize the Intel model names or generations on this page, because they refer to the _Intel Graphics generation_, and not the _Intel Processor generation_. For information on how to identify the integrated graphics in your system, please see [Intel's documentation](https://www.intel.com/content/www/us/en/support/articles/000005510/graphics.html).

> [!IMPORTANT]
> On some computers, the Intel Graphics driver may refuse to install with an error saying it is "not validated for your computer." If this happens, you will need to manually install the driver using [this guide](https://www.intel.com/content/www/us/en/support/articles/000057389/graphics.html).

#### [Gen7 Graphics - Found on Ivy Bridge, Haswell, and Bay Trail processors (2012 - 2013)](#windows-intel-gen7)
<i><sup>Also known as "Intel HD Graphics 2500" and "Intel HD Graphics 4000" on 3rd Generation Intel CPUs. For a complete listing of affected processor models, see [here](https://en.wikipedia.org/wiki/List_of_Intel_graphics_processing_units#Gen7).</sup></i>

You _must_ have driver version 10.18.10.5161 or newer installed, as the drivers which Windows 10 installs automatically are not compatible with Sodium and will cause the game to freeze or crash at startup. **This problem can only be fixed by installing the latest drivers from [here](https://www.intel.com/content/www/us/en/download/18606/intel-graphics-driver-for-windows-15-33.html).**

#### [Gen11 Graphics - Found on Ice Lake processors (2019)](#windows-intel-gen11)
<i><sup>Also known as "Intel UHD Graphics" and "Intel Iris Plus Graphics" on 10th Generation Intel CPUs. For a complete listing of affected processor models, see [here](https://en.wikipedia.org/wiki/List_of_Intel_graphics_processing_units#Gen11).</sup></i>

On some computers, you may encounter issues where parts of the world "flicker" when placing or breaking blocks. This is caused by a graphics driver bug, and can only be fixed by installing the latest drivers from [here](https://www.intel.com/content/www/us/en/download/776137/intel-7th-10th-gen-processor-graphics-windows.html).