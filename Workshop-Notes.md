# CEPSparker and UXPScriptSparker

These are two meta-projects. 

`CEPSparker` is the older one, aimed at CEP/JS/ExtendScript and does not have all latest the bells and whistles. 

`UXPScriptSparker` is the newer one, currently aimed at UXPScript/ExtendScript/Node.

Both of these meta-projects are like Swiss army knives: they contain a whole bunch of useful tools into a single meta-project and allow me to start a new project with all the infrastructure I will need: logging, debugging, testing, utilities and tools, building...

Everything is written out long-hand and effort was made to make it human-readable. 

A developer should be able to at least verify what each script does, and, if desired, tweak them if they want to.

Both meta-projects contain a subfolder 'Templates' with a lot of template code - code that is not runnable as-is, but first needs to go through a search-and-replace process to make it into actual code.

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

# Hands On UXPScriptSparker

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

# Don't copy to debug

Both meta-projects, _CEPSparker_ and _UXPScriptSparker_, are set up to avoid 'install to debug' or 'copy to debug'. 

In my experience, many developers will take their source code and then install it into the target Creative Cloud application, duplicating a whole host of files in the process. 

Having two copies of source code on your computer is an invitation for disaster. 

In the past, I used this approach too and invariably found myself editing the wrong copy of the source code, as I was stepping in the debugger and making tweaks to the installed code rather than the code in the repository.

The helper scripts in the Sparker meta-projects instead use symbolic links to make the source code 'appear' in the application's designated folders, so there is ever only one copy of the source code and any changes you'd make will be to the actual source code in the local copy of the repository.

# VSCode workspaces/ExtendScript debugging

Both meta-projects come with pre-made VSCode workspace files. 

In VSCode, select _File - Open Workspace from File..._ and navigate into the ColoredTextFrames/VSCode directory, then open the `ColoredTextFrames.code-workspace` file. Trust the authors when asked the question.

That will also give you a one or more pre-made ExtendScript debug configurations. 

There is one config in UXPScriptSparker, and there are multiple useful debug configs in the CEPSparker meta-project.

When running an ExtendScript debug configuration, as soon as you hit the 'Play' button, you need to bring the InDesign application to the foreground (e.g. use Command-Tab or Alt-Tab). 

For some reason, ExtendScripts don't run well in InDesign Desktop unless the application is frontmost. 

# UXPScript Debugging

UXPScript debugging for InDesign is done by using the _Adobe UXP Developer Tool_. 

Launch InDesign, then launch the tool, and click _Debug_. 

Drag and drop the `run_as_UXPScript.idjs` file into the window to start the debug session.

# Logging

Extensive logging is a powerful tool when it comes to diagnosing and debugging, but unless this is done properly from the start of the project, it is often dropped by the way-side and instead all bits and bobs with 'ad-hoc' logging statements are then plastered into the code when some problem emerges. 

Having been caught out too many times in my past, I now will always _first_ make sure logging infrastructure is part of the project. 

Both meta-projects contain logger modules which support typical things like log levels, log-to-console and log-to-file. Extensive logging also goes hand-in-hand with defensive code: your code should _never_ fail silently. If anything is wrong or odd, emit a log entry.

## Log method context

The logging infrastructure provided will deduct the name of the method so we never need to mention the name of the method. 

In other words, don't do

```
function myfunc() {
   UXES.logError("myfunc", "something bad happened");
}
```
instead do:
```
function myfunc() {
   UXES.logError(arguments, "something bad happened");
}
```

The second form will auto-adjust when we should later decide that the method should be renamed to 'myBetterFunc', or when we copy-paste a blob of code from one method to a similar method.

## Log Entry, Log Exit

I also am a strong advocate of consistent logging of entry and exit into and out of methods. 

Often I need to debug a situation where I cannot use a debugger tool, and switching on entry/exit logs is one way I can still figure out what is going on.

This needs to be done from the start of the project and religiously adhered to.

Caveats: don't emit logging from functions that are used by the logging framework.

The SparkerConfig app has an option to disable/enable log entry/log exit statements; I strongly recommend this be turned on.

Example:

https://github.com/zwettemaan/InDesignBrot/blob/main/InDesignBrot_helpers/shared/utils.js#L11

# Comments

There are two types of comments: documentation and clarification.

Sensible documentation comments are an asset, and need to be plentiful and added to the code in the right spot. I work hard to add more of this. I follow the JSDoc standard so these can be easily extracted from the code and made into online documentation.

Clarification comments are a problem, and make the code prone to 'comment rot'. I work hard to remove these all together.

# Constants and configuration

As a general rule, I will rarely use any literals in my code. I might make an exception for single characters or simple numerical values like 1 or 2, but even those will often be replaced with named constants.

The named constants are named so that they make clear what they are and it allows the reader of my code to distinguish between things that might be the same value, but mean different things. 

E.g. I might use a state machine algorithm, where `STATE_IDLE = 0` and also I will have a `LOG_LEVEL_NONE = 0`. If I were to use literal `0` in my code it would not be clear whether I meant `STATE_IDLE` or `LOG_LEVEL_NONE`. 

By naming the constants the code becomes much easier to grok.

I tend to separate my constants into two classes: 'readability' constants like `UXES.G.LOG_LEVEL_NONE`, and 'configuration' constants like `UXES.S.LOG_LEVEL`

https://github.com/zwettemaan/InDesignBrot/blob/main/InDesignBrot_helpers/shared/globals.js
https://github.com/zwettemaan/InDesignBrot/blob/main/InDesignBrot_helpers/shared/tweakableSettings.js

# Namespacing/Modules/Reduce globals

To reduce the footprint in the global space, I use a namespacing approach. 

Node.js and UXPScript also can use modules, but those do not work well in ExtendScript. 

Instead I am using a more primitive namespacing approach that works in ExtendScript too.

All framework functions, settings, constants are accessible as members of a JavaScript object that functions as a namespace.

This reduces the chances of clashes between names. 

The SparkerConfig app allows customizing the namespace used. I tend to use a 4-letter code for the global namespace for the framework.

UXPScriptSparker uses `UXES` by default. You can keep this or change this, as desired.

# DRY (Don’t Repeat Yourself)

Code sharing between UXPScript/ExtendScript/CEP/Node

I have an extensive library of 'stuff I've written before' and I find myself going back into my forest of git repos to dig up some function I wrote here or there. 

Often the function was written 'inside' one environment or the other.

The last few years, I've started structuring most of my JS toolbox code in a cross-platform manner.

That means, I am aiming for the lowest common denominator (ExtendScript), and writing code that works in ExtendScript as well as in UXPScript and Node/JS.

In order to assist with that process, all platform-dependent code is moved behind a set of APIs that provide commonly needed functionality.
 
For example, calling `UXES.alert(msg)` will work in all environments. 

The rest of the body of code will never call, say, ExtendScript's `alert()` directly. It will always call `UXES.alert()` and will make the rest of the code oblivious to platform dependencies.

The approach is similar to the ideas behind the use of a PC BIOS or device drivers: they hide the specifics behind some API.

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

A useful feature of VSCode is that it will use JSDoc comments in the source code and will show these when hovering over some related source code.

In the past I often used 'protective closures' where I placed some code inside a nameless function:
```
(function() {

var SomeGlobalVar;
...

UXES.exportedFunction = function exportedFunction() {
...
}

...

})();

This construct made `exportedFunction` available outside of the protective closure, by way of the `UXES` namespace, while `SomeGlobalVar` is only accessible inside the protective closure. 

However this does not work well with VSCode and JSDoc. Even though `exportedFunction` is exported, none of the JSDoc info added to it is used by VSCode.

# Hands On CEPSparker

Make a copy of the `CEPSparker` folder and give it a new descriptive name (e.g. `SampleImageServer`).

Open the `SampleImageServer` folder in Explorer or Finder.

Run the script `localDebugInstall`.

Run the _SparkerConfig_ app.

Leave everything as-is, except for the `STARTERCODE` - pick `ColoredTextFrames`, and the names: change them into _ColoredTextFrames_ and _Colored Text Frames_

<img width="597" alt="Screenshot 2023-05-31 at 2 10 58 PM" src="https://github.com/zwettemaan/UXPScriptSparker/assets/3396477/dd3f0913-76ec-42ba-8e53-786dc78d5680">

Click _Generate_

Now navigate into the `devtools` Folder and run the script `detachFromUXPScriptSparker`. 

This will 'decouple' our new `ColoredTextFrames` project from its parent meta-project, so it can start leading an independent life (e.g. you could now put it into its own repository). 

If you don't do this, the project would remain tied to the repository for the meta-project, which we don't want.

Start InDesign 2023 and navigate to the Scripts panel. Run either `User - ColoredTextFrames - run_as_ExtendScript.jsx` or `User - ColoredTextFrames - run_as_UXPScript.idjs`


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

# Testing

Test-driven code: write self-testing code

# Debug instrumentation

do while false, try catch

I prefer to see exceptions as something exceptional - i.e. my code will try very hard to NOT throw, and throw/catch is merely an extra safety net to help me catch bugs I did not anticipate.

Write defensive, self-debugging code by adding debug instrumentation

# Remote in CEP

Server-based panel UI for easy updating: move the UI code from locally stored ZXP into server-stored scripts. Run the panel UI from an iframe served from a remote host.

CEPSparker: hit the ground running and generate full-fledged starter code for an extension for any of the Creative Cloud apps.
JSInterface – the counterpart to CSInterface: Tap the full power of Node/JS from ExtendScript. Make asynchronous calls from ExtendScript into Node/JS.
Mix and match ExtendScript, CEP JavaScript and UXPScript
Efficient logging
If there is interest:

Writing ExtendScript DLLs: how to easily enhance ExtendScript with C++.
TypeScript-enabled CEP development
Transmogrifying InDesign EPUB output
Interesting stuff you can do with InDesign IDML files

# InDesign Debugging in CEP/JS/ExtendScript

The CEPSparker meta-project 
```
defaults write "com.adobe.indesign" NSAppSleepDisabled -bool YES
```
