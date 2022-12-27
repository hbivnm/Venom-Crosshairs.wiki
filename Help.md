# Buttons and settings explained
![TF2WSC b6.1 buttons and settings](https://i.imgur.com/gxFF0Hi.png)

1. This lets you choose the path to "Team Fortress 2", this is essential so TF2WSC knows where to put the config file.
2. Choose class.
3. Choose weapon.
4. Choose crosshair.
5. Cycle through the crosshairs, an easier form to browse available crosshairs.
6. "Add to EVERY _class_ weapon?", this label changes to currently selected class. As the label states, when checked, will add the currently selected crosshair to every weapon for the chosen class.
7. When checked, will add the crosshair to selected weapon AND all _primary_ weapons for every class.
8. When checked, will add the crosshair to selected weapon AND all _secondary_ weapons for every class.
9. When checked, will add the crosshair to selected weapon AND all _melee_ weapons for every class.
10. When checked, will add the crosshair to selected weapon AND all _miscellaneous_ weapons for every class.
11. Add crosshair to config.
12. Removes all selected crosshairs from preview list.
13. Preview list of currently chosen crosshairs for each weapon (multi-selection available by holding CTRL or SHIFT when selecting crosshairs with left mouse button).
14. Change the explosion effect for every explosion weapon chosen.
15. As label of button reads, will install (if no old TF2WSC config previously exists) the configured crosshairs or update the currently existing config.
16. Will remove any old TF2WSC config and install a fresh one with chosen crosshairs.
17. Will update the crosshair list and download missing crosshairs from the public crosshair [repo](https://github.com/hbivnm/TF2WSC-Crosshairs).
18. Hyperlink to the [TF2WeaponSpecificCrosshairs](https://github.com/hbivnm/TF2WeaponSpecificCrosshairs) repository.
19. Hyperlink to the creator's Steam profile.
20. Open/Close debugging console.
21. Hyperlink to the repo wiki.

# "Sanity check failed!"
If the sanity check failed you will be prompted with an error message.

## Error: sanity1
> The specified TF2 path does not seem to exist. Did you set the correct path?

Make sure that the path/directory you have entered/chosen actually exists.

## Error: sanity2
> The specified TF2 path does not contain "hl2.exe". Did you set the correct path?

The correct directory to choose is `/Team Fortress 2`, and not `/tf`.

## Error: sanity3
> Could not find "vtf2tga.exe". Please verify game files.

`vtf2tga.exe` exists in `/Team Fortress 2/bin`, this executable converts `.vtf`-files into `.tga`-files and is essential to render previews of crosshairs.

## Error: sanity4
> Could not find "tier0.dll". Please verify game files.

`tier0.dll` seems to be used by `vtf2tga.exe`.

## Error: sanity5
> Could not find "ffmpeg.exe". Please download the latest release of TF2WSC. (If that doesn't work create GitHub issue.)

`ffmpeg.exe` is used in TF2WSC to create `.png` previews of crosshairs.
