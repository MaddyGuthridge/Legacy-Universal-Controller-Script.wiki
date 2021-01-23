1. Download the latest release and extract it to your scripts directory. This is usually under `Documents > Image-Line > FL Studio > Settings > Hardware`.

2. Set the standard input to the script "Universal Controller" in FL Studio's MIDI settings. This should be the script that note events are sent through. Set any remaining inputs for your controller to the generic controller device.

3. Open the script output (view > script output) and follow the prompts. If things don't work as expected, join the [Discord Server](https://discord.gg/6vpfJUF) and let me know. This script is still in beta so don't expect things to work perfectly. I'll still try my hardest to help fix issues though.

4. If you want your controller to be automatically initialised, copy the output of autoinit.py from the console and save it under the folder instructed. Note that you must change the file extension to `.py` in order for this to work correctly. If you wish to use this script for multiple devices, it is recommended that you create a device-specific script for it, following the instructions on [this page](https://github.com/MiguelGuthridge/Universal-Controller-Script/wiki/Autoinit-Scripts).

# Important notes

 - Master faders and knobs are required to be assigned before remaining faders and knobs. They cannot be assigned with a number as well.

 - Not all control types are supported yet. If your controller has a control that isn't supported properly yet, let me know in the [Discord Server](https://discord.gg/6vpfJUF).