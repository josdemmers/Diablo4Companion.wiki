The settings menu allows you to switch between `System presets` matching your resolution.
Follow the steps on this page to create your own.

<img src="https://github.com/josdemmers/Diablo4Companion/blob/master/readme/readme-usage-003.png" height="300">

## Folder structure

See 2560x1440 for an example:
- [2560x1440](https://github.com/josdemmers/Diablo4Companion/tree/master/D4Companion/Images/2560x1440_SMF)


```
\---D4Companion:.
    \---Affixes
        |
    \---Aspects
        |
    \---Tooltips
        |    tooltip_all_equip.png
        |    tooltip_all_unequip.png
        |
    \---Types
        |    amulet_*.png
        |    boots_*.png
        |    chest_*.png
        |    gloves_*.png
        |    helm_*.png
        |    offhand_*.png
        |    pants_*.png
        |    ranged_*.png
        |    ring_*.png
        |    weapon_*.png
        |
    |   dot-affixes_1.png
    |   dot-affixes_2.png
    |   dot-aspects_1.png
```

### Affixes

In this folder you save all the affixes you want to detect.
File names do not matter.

### Aspects

In this folder you save all the aspects you want to detect.
File names do not matter.

### Tooltips

This folder contains the equip and unequip images.
Make sure to use the file names as shown in the example.

### Types

This folder contains all the item types. When using the `Lite mode` you only need the `weapon_all.png` image instead of a specific image for each weapon type. `Lite mode` will look for all items containing `Damage Per Second`.
Make sure to use the file names as shown in the example.

## Capture images

You can easily capture the required images by pressing `Shift + Windows Key + S`. Then use the snipping tool to draw a rectangle around the part you want to capture.

<img src="https://github.com/josdemmers/Diablo4Companion/blob/master/readme/wiki-systempreset-001.png" height="400">

1. Save the item types in the `Types` folder.
2. Needed to detect all weapons. Name this one `weapon_all.png` and save it in the `Types` folder. 
3. Save the rerolled affix location as `dot-affixes_2.png`.
4. Save the affix location as `dot-affixes_1.png`.
5. Save all the affixes in the `Affixes` folder.
6. Save the aspect location as `dot-aspects_1.png`.
7. Save all the aspects in the `Aspects` folder.
8. Save both the equip and unequip images in the `Tooltips` folder. Use `tooltip_all_equip.png` and `tooltip_all_unequip.png`.
