# CEPSparker and UXPScriptSparker

These are two meta-projects. 

`CEPSparker` is the older one, aimed at CEP/JS/ExtendScript and does not have all latest the bells and whistles. 

`UXPScriptSparker` is the newer one, currently aimed at UXPScript/ExtendScript/Node.

Both of these meta-projects are like Swiss army knives: they contain a whole bunch of useful tools into a single meta-project and allow me to start a new project with all the infrastructure I will need: logging, debugging, testing, utilities and tools, building...

They both contain a subfolder 'Templates' with a lot of template code - code that is not runnable as-is, but first needs to go through a search-and-replace process to make it into actual code.

https://github.com/zwettemaan/CEPSparker/tree/master/Templates
https://github.com/zwettemaan/UXPScriptSparker/tree/main/Templates

There is an embedded GUI app, _SparkerConfig_. 

Double-clicking the app's icon will pull the templates through the process and create a new project.

Everything is managed through command-line scripts. 

On Mac, these scripts are also double-clickable in the Finder. 

On Windows, these scripts need to be run from a command-line CMD window, preferably with Administrator privileges.

The scripts in the `Mac` or `Windows` subdirectories are helpers you can use all the time while working on the project.

The scripts in `devtools` are meta-scripts which can either 'roll back' the whole meta-project to a clean slate, or detach the meta-project from its Github repository, so it becomes a fresh, new project that can be added to its own git repository. 

For example, the `InDesignBrot` sample project was generated from `UXPScriptSparker`, then detached from it:

https://github.com/zwettemaan/InDesignBrot/tree/main

Note: the SparkerConfig app can be used to create any kind of 'sparker' meta-project framework. The `Templates` subfolder can be used to carry any kind of project structure.

# Hands on

Preparation for the hands on session: https://coppieters.nz/?p=696

Open the UXPScriptSparker folder in Explorer or Finder, and navigate into `Windows` or `Mac`.

Run the SparkerConfig app.

Leave everything as-is, except for the `STARTERCODE` - pick `ColoredTextFrames`.

Click _Generate_

On Windows, start a CMD window and navigate into the `Windows` folder. 
On Mac, start a Terminal and navigate into the `Mac` folder.

Run the script `localDebugInstall` (on Mac, it has a `.command` file name extension; on Windows it's a `.bat`).

Run the script `setupLocalLinks`

From here we'll do some spelunking in files and folders.

# Don't copy to debug

Both meta-projects are set up to avoid 'install to debug' or 'copy to debug'. 

In many cases, developers will take their source code and then  install it into their target application, duplicating a whole host of files in the process. 

Having two copies of source code on your computer is an invitation for disaster: in the past, I used this approach too and invariably found myself editing the wrong copy of the source code, as I was stepping in the debugger and making tweaks to the installed code rather than the code in the repositoru.

The helper scripts in the sparker meta-projects instead use symbolic links to make the source code 'appear' in the application's designated folders, so there is ever only one copy of the source code and any changes you'd make will be to the actual source code in the local copy of the repository.

# VSCode workspaces

Both meta-projects come with pre-created VSCode workspace files.

Once you've generated a project, you can simply open the workspace file from VSCode, and 'Trust'.

That will also give you a few pre-made debug configurations.

# InDesign Debugging in CEP/JS/ExtendScript

The CEPSparker meta-project 

# Reduce globals

To reduce the footprint in the global space, I use a namespacing approach. All framework functions, settings, constants are contained within a JavaScript object that functions as a namespace.

This reduces the chances of clashes between names. 

The SparkerConfig app allows customizing the namespace used - I tend to use a 4-letter code for the global namespace for the framework.

# DRY (Don’t Repeat Yourself)

Extensive code sharing between UXPScript/ExtendScript/CEP/Node

I have an extensive library of 'stuff I've written before' and I find myself going back into my forest of git repos to dig up some function I wrote here or there. 

Often the function was written 'inside' one environment or the other.

The last few years, I've started writing most of my JS toolbox code in a cross-platform manner.

That means, I am aiming for the lowest common denominator (ExtendScript), and writing code that works in ExtendScript as well as in UXPScript and Node/JS.

In order to help that process, all platform-dependent code is moved behind a set of APIs that provide commonly needed functionality. 

For example, calling `UXES.alert(msg)` will work in all environments. 

The rest of the body of code will never call `alert()` directly. It will always call `UXES.alert` and make the rest of the code oblivious to platform dependencies.

The approach is similar to the concepts behind a PC BIOS or device drivers: hide the specifics behind some API.

To see how this can work, you can have a look at a starter project generated from UXPScriptSparker or CEPSparker.

`InDesignBrot` is a sample project that was created from UXPScriptSparker, then detached from it. Here are a few links:

- `UXES.alert()`:

https://github.com/zwettemaan/InDesignBrot/blob/088b84520f1cfbfbfa1f44f98f53148bac1c6d05/InDesignBrot_helpers/jsx/utils.jsx#L10
https://github.com/zwettemaan/InDesignBrot/blob/088b84520f1cfbfbfa1f44f98f53148bac1c6d05/InDesignBrot_helpers/idjs/utils.idjs#L10
https://github.com/zwettemaan/InDesignBrot/blob/088b84520f1cfbfbfa1f44f98f53148bac1c6d05/InDesignBrot_helpers/node/utils.js#L10

- `UXES.setTimeout()`: 

https://github.com/zwettemaan/InDesignBrot/blob/088b84520f1cfbfbfa1f44f98f53148bac1c6d05/InDesignBrot_helpers/idjs/compat.idjs#L67
https://github.com/zwettemaan/InDesignBrot/blob/088b84520f1cfbfbfa1f44f98f53148bac1c6d05/InDesignBrot_helpers/jsx/compat.jsx#L82
https://github.com/zwettemaan/InDesignBrot/blob/088b84520f1cfbfbfa1f44f98f53148bac1c6d05/InDesignBrot_helpers/node/compat.js#L62

# JSDoc, VSCode, TypeScript

No protective closures!

# JSInterface

JSInterface is a separate component which I wrote a while ago to offer a counter-weight to what CSInterface is for CEP/JS.

JSInterface allows ExtendScript to transparently call into the CEP/JS code using a mechanism that is very similar to how CSInterface works.

From CEP/JS you would call into ExtendScript 

```
var number = 2;
var script = "var result = sqr(" + number + "); var stringResult = '' + result; stringResult";
var csInterface = new CSInterface();
csInterface.evalScript(script, function(result) { console.log(result) }); 
```

# Shared Service Modules: transparently call across divides into services provided in server, ExtendScript or CEP JavaScript code.
– allow ExtendScript to call Node/JS functions
– allow server-based code running in an iframe to call ES functions
– …
Efficient debugging, e.g.
– how to debug the startup code for a panel
– in a single debug session, debug ExtendScript, CEP JavaScript and browser-side JavaScript, all at the same time. This technique only applies to some Creative Cloud apps.
Server-based panel UI for easy updating: move the UI code from locally stored ZXP into server-stored scripts. Run the panel UI from an iframe served from a remote host.
Test-driven code: write self-testing code
Write defensive, self-debugging code by adding debug instrumentation
CEPSparker: hit the ground running and generate full-fledged starter code for an extension for any of the Creative Cloud apps.
JSInterface – the counterpart to CSInterface: Tap the full power of Node/JS from ExtendScript. Make asynchronous calls from ExtendScript into Node/JS.
Mix and match ExtendScript, CEP JavaScript and UXPScript
Efficient logging
If there is interest:

Writing ExtendScript DLLs: how to easily enhance ExtendScript with C++.
TypeScript-enabled CEP development
Transmogrifying InDesign EPUB output
Interesting stuff you can do with InDesign IDML files