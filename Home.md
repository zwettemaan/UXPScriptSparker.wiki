Welcome to the UXPScriptSparker wiki!

# Getting started

You can either clone the repository, or download the repository .zip file from Github.

If you download the .zip, decompress it first.

Navigate into the Mac or Windows subfolder, depending on your platform.

On Windows you might have to contend with some blue _Windows Defender_ '_Windows protected your PC warning_' dialogs. If and when that happens, click _More Info_ and _Run Anyway_ when that happens.

On Mac, you need to de-quarantine the software. Right-click the `initialSetupConfigApp.command`. Then click the `Open` button.

Now double-click the _SparkerConfig_ (Mac) or _SparkerConfig.exe_ (Windows) and configure the starter code. 

Pick the _ColoredTextFrames_ option in the _STARTERCODE_ field dropdown.

Click _Generate_.

If you want, you can now strip away the UXPSparker templating infrastructure and retain only the generated code.

Navigate into the _devtools_ folder and double-click _detachFromUXPScriptSparker.bat_ or _detachFromUXPScriptSparker.command_.

Now double-click the _localDebugInstall.command_ or _localDebugInstall.bat_ script. This will make the generated code accessible to the InDesign Scripts panel: if InDesign 2023 is running, the script folder should appear.

Double-click either `run_as_ES.jsx` or `run_as_UXPScript.idjs` to run the UXPScriptSparker.js script in ExtendScript or UXPScript.