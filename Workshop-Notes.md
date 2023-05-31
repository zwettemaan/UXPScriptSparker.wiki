[CEPSparker and UXPScriptSparker](https://github.com/zwettemaan/UXPScriptSparker/wiki/CEPSparker-and-UXPScriptSparker)

[Hands On UXPScriptSparker](https://github.com/zwettemaan/UXPScriptSparker/wiki/Hands-On-UXPScriptSparker)

[Don't Copy to Debug](https://github.com/zwettemaan/UXPScriptSparker/wiki/Don't-copy-to-debug)

[ExtendScript Debugging](https://github.com/zwettemaan/UXPScriptSparker/wiki/ExtendScript-Debugging)

[UXPScript Debugging](https://github.com/zwettemaan/UXPScriptSparker/wiki/UXPScript-Debugging)

[Logging](https://github.com/zwettemaan/UXPScriptSparker/wiki/Logging)

[Comments](https://github.com/zwettemaan/UXPScriptSparker/wiki/Comments)

[Constants and Configuration](https://github.com/zwettemaan/UXPScriptSparker/wiki/Constants-and-Configuration)

[Namespacing Modules Reduce globals](https://github.com/zwettemaan/UXPScriptSparker/wiki/Namespacing-Modules-Reduce-globals)

[DRY (Don’t Repeat Yourself)](https://github.com/zwettemaan/UXPScriptSparker/wiki/DRY-(Don%E2%80%99t-Repeat-Yourself))

[JSDoc, VSCode, TypeScript](https://github.com/zwettemaan/UXPScriptSparker/wiki/JSDoc,-VSCode,-TypeScript)

[Hands On CEPSparker](https://github.com/zwettemaan/UXPScriptSparker/wiki/Hands-On-CEPSparker)

[ExtendScript Debugging For CEP](https://github.com/zwettemaan/UXPScriptSparker/wiki/ExtendScript-Debugging-For-CEP)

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
