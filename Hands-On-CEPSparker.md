Make a copy of the `CEPSparker` folder and give it a new descriptive name (e.g. `SampleImageServer`).

Open the `SampleImageServer` folder in Explorer or Finder.

Run the _SparkerConfig_ app.

Leave everything as-is, except for the `STARTERCODE` - pick `ImageBrowser`, and the various names: change them into _ImageBrowser_. None of this is terribly important.

<img width="607" alt="Screenshot 2023-05-31 at 3 55 59 PM" src="https://github.com/zwettemaan/UXPScriptSparker/assets/3396477/e2d63bd6-e41d-48bb-a580-6c63431cf3a2">

Click _Generate_

Now navigate into the `devtools` Folder and run the script `detachFromCEPSparker`. 

This will 'decouple' our new `ImageBrowser` project from its parent meta-project, so it can start leading an independent life (e.g. you could now put it into its own repository). 

If you don't do this, the project would remain tied to the repository for the meta-project, which we don't want.

Navigate into `Mac` or `Windows` and run the script `localDebugInstall`.

Start InDesign 2023 and 