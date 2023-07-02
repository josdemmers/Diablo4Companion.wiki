The settings menu allows you to switch between `System presets` matching your resolution.
Follow the steps on this page to create your own.

![Usage-3](https://github.com/josdemmers/Diablo4Companion/blob/master/readme/readme-usage-003.png)

## Folder structure

See 2560x1440 for an example:
- [2560x1440](https://github.com/josdemmers/Diablo4Companion/tree/master/D4Companion/Images/2560x1440)
- [2560x1440-Lite](https://github.com/josdemmers/Diablo4Companion/tree/master/D4Companion/Images/2560x1440-Lite)


```
\---D4Companion:.
    \---Affixes
        |
    \---Aspects
        |
    \---Tooltips
        |    tooltip_legendary.png
        |    tooltip_rare.png
        |    tooltip_unique.png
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

In this folder you drop all the affixes you want to be able to detect.

### Aspects

In this folder you drop all the aspects you want to be able to detect.

### Tooltips

This folder contains the left-top-border of the item tooltips. Add one for rare, legendary, and unique.

### Types

This folder contains all the item types. I recommend to follow the [2560x1440-Lite](https://github.com/josdemmers/Diablo4Companion/tree/master/D4Companion/Images/2560x1440-Lite) example which uses the `weapon_all.png`. Then you only need one image instead of one for each weapon item type. In this case you can skip the `offhand_focus_rare.png` and `offhand_focus_legendary.png` as well. This is because they also use `Damage Per Second`.

## Capture images

You can easily capture the required images by pressing `Shift + Windows Key + S`. Then use the snipping tool to draw a rectangle around the part you want to capture.
