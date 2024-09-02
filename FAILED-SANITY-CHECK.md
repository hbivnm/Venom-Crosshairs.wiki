# Error: 1
> The specified TF2 path does not seem to exist. Did you set the correct path?

Make sure that the path/directory you have entered/chosen actually exists.

# Error: 2
> The specified TF2 path does not contain "hl2.exe". Did you set the correct path?

The correct directory to choose is `\Team Fortress 2`, and not `\tf`.

# Error: 3
> Could not find "vtf2tga.exe". Please verify game files.

`vtf2tga.exe` exists in `\Team Fortress 2\bin`, this executable converts `.vtf`-files into `.tga`-files and is essential to render previews of crosshairs.

# Error: 4
> Could not find "tier0.dll". Please verify game files.

`tier0.dll` seems to be used by `vtf2tga.exe`.

# Error: 5
> Could not find "ffmpeg.exe". Please download the latest release of Venom Crosshairs. (If the issue persist please create a GitHub issue.)

`ffmpeg.exe` is used in Venom Crosshairs to create previews of crosshairs.

# Error: 6
> Could not find "vpk.exe". Please verify game files.

`vpk.exe` is used to detect "no explosion" `.vpk`-files (causes issues in combination with Venom Crosshairs config, see [FAQ](https://github.com/hbivnm/Venom-Crosshairs/wiki/FAQ)).

# Error: 7
> Venom Crosshairs found within TF2 custom folder!

In order for Venom Crosshairs to work properly, Venom Crosshairs should **not** be extracted to your custom TF2 folder. Please move the downloaded release anywhere else but `\tf\custom`.