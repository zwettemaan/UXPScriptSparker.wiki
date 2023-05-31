Preparation for the hands on session: https://coppieters.nz/?p=696

Make a copy of the `UXPScriptSparker` folder and give it a new descriptive name (e.g. `ColoredTextFrames`).

Open the `ColoredTextFrames` folder in Explorer or Finder.

To run scripts we use a command line. 

On Windows, we need to start a CMD window and navigate into the `Windows` folder; we'll be running `.bat` files.

On Mac, we can start a Terminal and navigate into the `Mac` folder; we'll be running `.command` files.

Run the _SparkerConfig_ app.

Leave everything as-is, except for the `STARTERCODE` - pick `ColoredTextFrames`, and the names: change them into _ColoredTextFrames_ and _Colored Text Frames_

<img width="597" alt="Screenshot 2023-05-31 at 2 10 58 PM" src="https://github.com/zwettemaan/UXPScriptSparker/assets/3396477/dd3f0913-76ec-42ba-8e53-786dc78d5680">

Click _Generate_

Now navigate into the `devtools` Folder and run the script `detachFromUXPScriptSparker`. 

This will 'decouple' our new `ColoredTextFrames` project from its parent meta-project, so it can start leading an independent life (e.g. you could now put it into its own repository). 

If you don't do this, the project would remain tied to the repository for the meta-project, which we don't want.

Run the script `localDebugInstall`.

Start InDesign 2023 and navigate to the Scripts panel. 

Run either `User - ColoredTextFrames - run_as_ExtendScript.jsx` or `User - ColoredTextFrames - run_as_UXPScript.idjs`
