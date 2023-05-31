[CEPSparker and UXPScriptSparker](https://github.com/zwettemaan/UXPScriptSparker/wiki/CEPSparker-and-UXPScriptSparker)

[Hands On UXPScriptSparker](https://github.com/zwettemaan/UXPScriptSparker/wiki/Hands-On-UXPScriptSparker)

[Don't Copy to Debug](https://github.com/zwettemaan/UXPScriptSparker/wiki/Don't-copy-to-debug)

[VSCode Workspaces/ExtendScript debugging](https://github.com/zwettemaan/UXPScriptSparker/wiki/VSCode-workspaces-ExtendScript-debugging)

[UXPScript Debugging](https://github.com/zwettemaan/UXPScriptSparker/wiki/UXPScript-Debugging)

[Logging](https://github.com/zwettemaan/UXPScriptSparker/wiki/Logging)

[Comments](https://github.com/zwettemaan/UXPScriptSparker/wiki/Comments)

[Constants and Configuration](https://github.com/zwettemaan/UXPScriptSparker/wiki/Constants-and-Configuration)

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

Run the _SparkerConfig_ app.

Leave everything as-is, except for the `STARTERCODE` - pick `ImageBrowser`, and the various names: change them into _ImageBrowser_. None of this is terribly important.

<img width="607" alt="Screenshot 2023-05-31 at 3 55 59 PM" src="https://github.com/zwettemaan/UXPScriptSparker/assets/3396477/e2d63bd6-e41d-48bb-a580-6c63431cf3a2">

Click _Generate_

Now navigate into the `devtools` Folder and run the script `detachFromCEPSparker`. 

This will 'decouple' our new `ImageBrowser` project from its parent meta-project, so it can start leading an independent life (e.g. you could now put it into its own repository). 

If you don't do this, the project would remain tied to the repository for the meta-project, which we don't want.

Navigate into `Mac` or `Windows` and run the script `localDebugInstall`.

Start InDesign 2023 and 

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
