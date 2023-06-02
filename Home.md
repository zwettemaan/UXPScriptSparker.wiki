Welcome to the UXPScriptSparker wiki!

# Getting started

You can either clone the repository, or download the repository .zip file from Github.

![Screenshot-2023-04-24-at-10 26 47-AM-1024x581](https://user-images.githubusercontent.com/3396477/233925315-d18b7290-f7e4-48b6-8b48-3e78389152e0.png)

If you download the .zip, decompress it first.

Navigate into the _Mac_ or _Windows_ subfolder, depending on your platform.

On Windows you might have to contend with some blue _Windows Defender_ '_Windows protected your PC warning_' dialogs. If and when that happens, click _More Info_ and _Run Anyway_.

On Mac, you need to de-quarantine the software. Right-click the `initialSetupConfigApp.command`. Then click the `Open` button.

You might need to allow the Terminal program to proceed: by default command line script are blocked from accessing files and features. When alerted, go to the _System Settings - Privacy and Security_, and allow the Terminal to perform the operation it wants to perform.

![Screenshot-2023-04-24-at-10 28 44-AM](https://user-images.githubusercontent.com/3396477/233925472-472e37d2-879a-4a9d-bb9c-c5bc1accb736.png)

![Screenshot-2023-04-24-at-10 28 53-AM](https://user-images.githubusercontent.com/3396477/233925500-77a6716f-8e06-487c-8009-bff751fe20f1.png)

Now double-click the _SparkerConfig_ (Mac) or _SparkerConfig.exe_ (Windows) and configure the starter code. 

Pick the _ColoredTextFrames_ option in the _STARTERCODE_ field dropdown.

![Screenshot-2023-04-24-at-10 31 56-AM](https://user-images.githubusercontent.com/3396477/233925656-1c507ead-fc66-46ea-a559-b33f4de66031.png)

Click _Generate_.

If you want, you can now strip away the UXPSparker templating infrastructure and retain only the generated code.

Navigate into the _devtools_ folder and double-click _detachFromUXPScriptSparker.bat_ or _detachFromUXPScriptSparker.command_.

Now double-click the _localDebugInstall.command_ or _localDebugInstall.bat_ script. This will make the generated code accessible to the InDesign Scripts panel: if InDesign 2023 is running, the script folder should appear.

![Screenshot 2023-04-24 at 7 24 35 PM](https://user-images.githubusercontent.com/3396477/233927222-f0390c71-fce4-4b65-9f2b-c37872b71650.png)

Double-click either `run_as_ES.jsx` or `run_as_UXPScript.idjs` to run the UXPScriptSparker.js script in ExtendScript or UXPScript.

For debugging, you can debug in either environment. 

The ExtendScript wrapper can be debugged in VSCode with the ExtendScript debugger installed. There is a VSCode workspace in the environment which has a configuration pre-made.

The UXPScript wrapper can be debugged using the Adobe UXP Developer Tool.