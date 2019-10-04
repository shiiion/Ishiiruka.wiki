# PrimeHack isn't working because of....

These are the most common problems:
* Cheats need to be enabled `Config > General`
* The sensor bar position must be a the top. `Config > Wii > Sensor Bar Position`
* If your PrimeHack settings aren't working, the file may have broken. This can be solved by deleting `hack_config.ini`, which is in the same folder as Dolphin.exe
* I cannot select my visor/beams! Please refer to [PrimeHack's settings to select your beam/visor buttons.](https://github.com/shiiion/Ishiiruka/wiki/Installation#primehack--fps-settings)

# Visual Glitches

There isn't one perfect configuration for Dolphin, results vary based on hardware, software and drivers.
Here are some known problems and solutions:

* Screen flickering, sometimes crashes and general visual glitches can often be solved by enabling GPU Sync, however this can cause a small performance hit:
![](https://i.imgur.com/i59iLRV.png)

* Screen flickering/overlay glitches, and black bar: Try enabling External Frame Buffer (XFB):
![](https://i.imgur.com/oNjJl8w.png)

* Prime 2 Scan Visor not working: Disable EFB to Texture, as this breaks Prime 2's scan visor.
![](https://i.imgur.com/3ZSeIBU.png)

Sometimes this setting is required to prevent crashes/glitches, so a work-around is binding a key to toggle EFB To Texture by going to `Options > HotKeys > Graphics`:
![](https://i.imgur.com/sE4YnEL.png)

# Performance Increases

Once again, people get different results on different hardware, but there are some known speedups.

* Enable **Dual Core** and (if you want faster loading times) **Speed up Disc Transfer Rate**

![](https://i.imgur.com/Kioll9J.png)

* **Skip EFB Access from CPU**

![](https://i.imgur.com/NXJ4oBw.png)

## Enhancements tab

**These settings depend on what your hardware can take and what kind of hardware you have, so to get the best settings for you, we recommend you try things.**

* **Ubershaders: Hybrid**, this setting can reduce stuttering, particularly when loading new rooms.
* **Anti-Aliasing**, on some computers, this setting can really destroy performance. If you're having issues, try reducing it. (I personally disable it entirely and my game looks great)

![](https://i.imgur.com/MvMLjmh.png)

# Known Bugs
This is a list of some bugs we're aware of and planning to fix. If there are any missing, please report them on the [PrimeHack Discord](https://discord.gg/tchQne2).
* Camera Free movement during puzzles (Prime 3)
* Camera doesn't track certain targets while moving.
* Broken camera in Meta Ridley fight (Prime 3)
* FOV slider allows visual bugs. To solve this, don't exceed 101 for MP1/2 and don't exceed 94 for MP3