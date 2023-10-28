# How to ignore similar affixes

Affixes similar to e.g. `Damage reduction` will be detected as well if you only add `Damage reduction`.
This can happen with:
* Damage Reduction from Distant Enemies
* Damage Reduction from Close Enemies
* Damage Reduction from Elites
* Damage Reduction while Fortified
* Etc.

To prevent this add the similar affixes you don't want as well and change their color to `red`.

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

# Missing dll exception from Emgu.CV.CvInvoke

`System.TypeInitializationException: The type initializer for 'Emgu.CV.CvInvoke' threw an exception.
 ---> System.DllNotFoundException: Dll was not found.`

Emgu.CV has a dependency on `cvextern`, which requires multiple dlls from the Windows `Media Feature Pack`.
This is not installed by default for Windows version `Windows Pro N`.
The exception can be solved by installing this `Media Feature Pack`.







