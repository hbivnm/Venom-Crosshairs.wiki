## What does Venom Crosshairs specifically do?

When installing a config through Venom Crosshairs, a new folder in `\tf\custom` called `_VenomCrosshairsConfig` will be created. This folder will contain crosshair material files and scripts necessary for your chosen weapon-specific crosshairs.

`\tf\custom` is the ONLY part of Team Fortress 2 that Venom Crosshairs will read/write to, more specifically Venom Crosshairs will not modify anything outside of the created `_VenomCrosshairsConfig` folder.

## My Soldier/Demoman weapon crosshairs are all default!

Remove any "no explosion" `.vpk`-files you might have within `\tf\custom`.

Setting explosion particles in the weapon scripts collide with all "no explosion" `.vpk`-files.

## How do I add my own crosshairs to Venom Crosshairs?

You can add your own crosshairs by copying the `.vmt`- and `.vtf`-file to `\resources\materials` in Venom Crosshairs.

Once placed inside, reload the crosshair list by opening the settings window (cogwheel) and clicking "Reload crosshairs".

Venom Crosshairs will take care of the rest (such as preview images).

If you are still confused you can watch [this](https://www.youtube.com/watch?v=e5nlCwnYe9g) short tutorial video by [iMicro](https://www.youtube.com/@iMicro).

## I'm stuck at copying materials/adding scripts! What do I do?  

If Venom Crosshairs is getting stuck during these steps, you need to make sure the related files (and the game itself) are completely closed.  

Venom Crosshairs will be prevented from accessing files while they are open/in-use.

## How do I change color of the crosshairs?

This is done through in-game commands `cl_crosshair_red`, `cl_crosshair_green` and `cl_crosshair_blue`.

## How do I change the size of the crosshairs?

This is done through the in-game command `cl_crosshair_scale`.