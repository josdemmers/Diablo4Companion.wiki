> [!CAUTION]
> This is the old wiki entry for the v2 release.

The settings menu allows you to switch between `System presets` matching your resolution.
Follow the steps on this page to create your own.

<img src="https://github.com/josdemmers/Diablo4Companion/blob/template-matching/readme/readme-004.png" height="300">

## Naming convention

To keep all system presets organized the folder name should contain the resolution and relevant in-game settings, including the language.
For example:
```
2160p_HLF_en : HDR Large Font, English
1400p_SMF_en : SDR Medium Font, English
1080p_HSF_en : HDR Small Font, English
```

### Languages

| Language | code |
| --- | --- |
| English | en  |
| Brazilian Portuguese | pt-br |
| Chinese (Simplified) | zh-CN |
| Chinese (Traditional) | zh-CHT |
| French | fr  |
| German | de  |
| Italian | it  |
| Japanese | ja  |
| Korean | ko  |
| Polish | pl  |
| Russian | ru  |
| Spanish (EU) | es-ES |
| Spanish (LA) | es-US |
| Turkish | tr  |

## Folder structure

See [1440p_SMF_en](https://github.com/josdemmers/Diablo4Companion/tree/master/downloads/systempresets-v2/images/1440p_SMF_en) for an example:

```
\---D4Companion:.
    \---Affixes
        \---Equipment
            |
        \---Sigils
            |
    \---Aspects
        \---CagedHearts
            |
        \---Equipment
            |
    \---Tooltips
        |    tooltip_kb_all.png
        |
    \---Types
        |    amulet_*.png
        |    aspect_all.png
        |    boots_*.png
        |    chest_*.png
        |    gloves_*.png
        |    helm_*.png
        |    offhand_*.png
        |    pants_*.png
        |    ranged_*.png
        |    ring_*.png
        |    sigil_all.png
        |    weapon_all.png
        |
    |   dot-affixes_1.png
    |   dot-affixes_2.png
    |   dot-aspects_1.png
    |   dot-aspects_2.png
    |   dot-aspects_3.png
```

### Affixes

In this folder you save all the affixes you want to detect.
File names do not matter.

### Aspects

In this folder you save all the aspects you want to detect.
File names do not matter.

### Tooltips

This folder contains images to recognize the item tooltip.
Make sure to use the file names as shown in the example.
- For keyboard/mouse: `tooltip_kb_all.png`
- For game controllers: `tooltip_gc_*`. e.g. 'tooltip_gc_square.png' or `tooltip_gc_x.png`

### Types

This folder contains all the item types. For mainhand weapons you only need the `weapon_all.png` image. However, ranged, offhand, and shield require their own images.
Make sure to use the file names as shown in the example.

## Capture images

You can easily capture the required images by pressing `Shift + Windows Key + S`. Then use the snipping tool to draw a rectangle around the part you want to capture.

<img src="https://github.com/josdemmers/Diablo4Companion/blob/template-matching/readme/wiki-systempreset-001.png" height="400">

1. Save the item types in the `Types` folder. This is not needed for your mainhand weapons, those use the 'Damage per second' image.
2. Needed to detect all weapons. Name this one `weapon_all.png` and save it in the `Types` folder. 
3. Save the affix location as `dot-affixes_1.png`.
4. Save the enchanted affix location as `dot-affixes_2.png`.
5. Save all the affixes in the `Affixes` folder.
6. Save the aspect location as `dot-aspects_1.png`.
7. Save all the aspects in the `Aspects` folder. You need to use a unique part of the aspect description. You can also a multiple small parts of the aspect description.
8. Save the `Shift` image as `tooltip_kb_all.png` in the `Tooltips` folder.

## Testing

Start by creating the tooltip image `tooltip_kb_all.png` and save it in your `Tooltips` folder.
* Now start the app, go to `Settings`, and choose your `System preset`.
* Go to `Affixes` and enable the `Affix Overlay`.
* Go to `Debug` and check if the tooltip is detected. You should see a red rectangle like in the image below.

<img src="https://github.com/josdemmers/Diablo4Companion/blob/template-matching/readme/wiki-systempreset-002.png" height="400">

If the width does not match the tooltip you can adjust it using the `Tooltip width` setting.

* Next step is to collect all the other required images. You can use the debug tab to test those images as well.

## Sharing

You can share your created preset with others by sending me zip file containing all the images.
* Create a new GitHub issue and add your zip file as attachment.
* Or post the zip file on Discord.

Another option is to create a pull request. This requires the following steps:
1. Add your images in: [tree/master/downloads/systempresets-v2/images](https://github.com/josdemmers/Diablo4Companion/tree/master/downloads/systempresets-v2/images)
2. Add your zip file in: [tree/master/downloads/systempresets-v2](https://github.com/josdemmers/Diablo4Companion/tree/master/downloads/systempresets-v2)
3. Update [blob/master/downloads/systempresets-v2/systempresets.json](https://github.com/josdemmers/Diablo4Companion/blob/master/downloads/systempresets-v2/systempresets.json)

### systempresets.json

* FileName: Name of the zip file.
* Resolution: In-game setting.
* Config: In-game setting.
* Language: In-game setting. (See [languages](https://github.com/josdemmers/Diablo4Companion/wiki/v2-%E2%80%90-How-to-create-a-new-System-Preset#languages))
* TooltipWidth: App setting. (See debug)
* BrightnessThreshold: App setting. (See debug)