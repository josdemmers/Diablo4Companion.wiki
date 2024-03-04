> [!CAUTION]
> This is the old wiki entry for the v2 release.

# How to enable controller support

Go to settings and turn on `Controller Mode`.

<img src="https://github.com/josdemmers/Diablo4Companion/assets/8627157/385a61ab-fb31-485b-83cf-86d02d352350" height="300">

Press the configuration icon add the icon(s) matching your controller.

<img src="https://github.com/josdemmers/Diablo4Companion/assets/8627157/9bc013f7-d385-4f2c-a235-08eaa644901b" height="300">

# How to ignore similar affixes

Affixes similar to e.g. `Damage reduction` will be detected as well if you only add `Damage reduction`.
This can happen with:
* Damage Reduction from Distant Enemies
* Damage Reduction from Close Enemies
* Damage Reduction from Elites
* Damage Reduction while Fortified
* Etc.

Example mapping:

![image](https://github.com/josdemmers/Diablo4Companion/assets/8627157/f3494370-13bd-44f5-90c9-3e1208beb543)
![image](https://github.com/josdemmers/Diablo4Companion/assets/8627157/63dab4e8-bc07-48a4-a2a3-058ec20e915b)

To prevent this add both affixes and change the affix you don't want to `red`.

# How to map an affix with an image

Go to affixes and select the config icon of the affix you want to map with an image.

![image](https://github.com/josdemmers/Diablo4Companion/assets/8627157/8bc1ae62-7143-4964-8b15-bc14506aa30c)

A new window opens that shows all available images from your `\Affixes\Equipment\` folder.

<img src="https://github.com/josdemmers/Diablo4Companion/assets/8627157/c128986d-1e14-4b82-b243-bd6972dcccd9" height="300">

Use the `+` icon to add an image and the `-` icon to remove an image from the mapping.
For most affixes you only need to add one image. See the next section on how to handle multiline affixes.

## Multiline affixes

When an affix has multiple lines you could need more than one image. For example with the `Damage Reduction from Close Enemies` affix.

<img src="https://github.com/josdemmers/Diablo4Companion/assets/8627157/b512b004-9d3c-4312-9144-9073a0a89e4c" height="300">

You can create two images for this affix, `damage reduction` and `close` and add them both to the mapping.

<img src="https://github.com/josdemmers/Diablo4Companion/assets/8627157/f5e192a4-6163-4142-9bff-edb0421c4bdc" height="300">

# Micro stutters with High-End PC and g-sync

If you experience micro stutters on a high-end PC check if you have g-sync enabled.
The Diablo IV Companion App is not compatible with g-sync. So far the only workaround is to turn this feature off.

# Missing dll exception from Emgu.CV.CvInvoke

`System.TypeInitializationException: The type initializer for 'Emgu.CV.CvInvoke' threw an exception.
 ---> System.DllNotFoundException: Dll was not found.`

Emgu.CV has a dependency on `cvextern`, which requires multiple dlls from the Windows `Media Feature Pack`.
This is not installed by default for Windows version `Windows Pro N`.
The exception can be solved by installing this `Media Feature Pack`.

# Missing green/red dots even when overlay app icon is visible

This is often caused by a configuration issue, either ingame or your windows settings. 
It's also possible the system preset is out-of-date. Press the update/download button to make sure you have the latest.

To solve possible configuration issues, make sure the system preset you selected matches your ingame settings.

<img src="https://github.com/josdemmers/Diablo4Companion/assets/8627157/63be95e9-a95c-4b60-bda8-919f74ced8bd" height="200">

- Resolution
- Font size
- SDR or HDR
- Language

The Diablo4Companion settings for the tooltip width and the brightness threshold can be changed at the debug window.

Finally check if your ingame brightness settings match the defaults. Should be close to this:

<img src="https://github.com/josdemmers/Diablo4Companion/assets/8627157/e3a93234-93f0-4f33-a9fd-d27feefdcb97" height="200">

# Missing overlay app icon in the top left corner

When the overlay is turned on and Diablo IV is running but you still don't see the overlay icon in the top left corner it is probably blocked by security software. The following software is known to cause problems:
- Riot Vanguard







