This is where it gets complicated. Consider a fully functioning CEP panel. 

Under the hood, there are _two_ engines at work. 

One is a CEP/Node.js/JavaScript engine, which uses a modern JavaScript and runs in a totally separate process. Essentially is a more or less headless version of Chromium which renders its output into an InDesign panel.

The other engine is an ExtendScript engine, which uses an ancient dialect of JavaScript and is closely intertwined with the host application. 

It does not run in a separate process, and often runs on the main thread of the application, so the application becomes non-responsive when an ExtendScript is running.

These engines interact via a callback interface. JavaScript engines can send scripts to an ExtendScript engine, and receive a callback when the script completes.

There are a number of notable differences between the engines.

# Separate Processes (JS) vs. Single Thread (ES)

If a user has many CEP panels, then each of these panels will be handled by a dedicated JavaScript engine, running in a separate process.

The ExtendScript side of these many CEP panels is handled by the native app, and some of these apps have a concept of 'engine'. 

These ExtendScript engines are not really true engines. They are essentially just gobs of memory with ExtendScript global variables in them. They don't run concurrently. Only one of these engines can run, and as soon as one runs, it locks up the user interface of the native app.

# App Lifetime vs. Panel Lifetime

These engines also have different life times. 

When we close and re-open a CEP panel, we stop a Chromium process, and start a new one. The restarted process starts with a blank slate. 

When we close and re-open a CEP panel, we end up interacting with the same ExtendScript engine as before. It depends on the host app what that means - in the case of InDesign, it means that we inherit whatever data was left behind when the panel was closed. InDesign ExtendScript engines are persistent - they live on until InDesign quits.

We can open and close CEP panels and use a debugger to observe what the panel does when it starts up - but there is a difference between running a CEP panel after a cold start and after the same panel has run before. 

To observe a 'real' cold start we need to quit InDesign.

It is important to keep a mental picture of these engines and when they are started and what state their global space has retained.

When we launch the panel, a new process is created to run the CEP/JS/Node.js code. It will also check whether its associated ExtendScript engine already exists. If no ExtendScript engine exists, it will be created. In case the host app is InDesign, this auto-created engine is _not debuggable_: we cannot connect to it from VSCode. It's not a bug, it's a feature. 

By performing a careful dance we can work around this issue.

# Debug workflow - basic

I've come up with the following debug workflow.

1) Launch VSCode

2) Open the project workspace

3) Launch InDesign and close the panel if it is open. 

4) Quit InDesign. It is important that InDesign be quit _without_ the panel showing

5) Launch InDesign. At this very moment, the CEP panel is not showing and has not been launched, so _no_ engines are active. Do not open the panel yet!

6) Switch to VSCode, and select the debug configuration _Preload Engine..._. 

7) Click the Play button, and immediately bring InDesign to the foreground. An InDesign dialog should appear.

<img width="267" alt="Screenshot 2023-05-31 at 7 54 51 PM" src="https://github.com/zwettemaan/UXPScriptSparker/assets/3396477/7301a03a-85e1-45b9-93d8-135413c16f24">

We've now created an ExtendScript engine whose name _exactly_ matches the ExtendScript engine that the CEP panel internals will attempt to create.

At this very moment, we have only one (empty) engine active: the ExtendScript engine. No Chromium engine is running yet.

8) Open the panel. The CEP infrastructure will create a Chromium process, and will notice that an ExtendScript engine already exists, so it will use that engine, rather than create a new one. And the existing engine is debuggable because we created it from VSCode.

9) We can now open a Chrome web browser and visit http://localhost:<port> to debug the CEP/JS side of the panel. At any time we can also run the _Attach..._ debug config in VSCode to attach to the 'live' ExtendScript engine. 

We can put in breakpoints and inspect globals from both ends, and trace how the two engines interact if need be.

# Debug workflow - advanced

The previous debug workflow has a disadvantage: the CEP initialization code will run before we have a chance to attach the Chrome debugger.

To work around this, the CEPSparker code has some useful settings: you can change
```
SPRK.S.MANUAL_START_FROM_CHROME      = true;
```
in `tweakableSettings.js`. 

If we now re-execute our debug workflow, the panel will not initialize. You need to bring up the Chrome debugger console and manually trigger the panel initialization code, at which time you can analyze it.

# Debug workflow - tricks

- Re-running jsx file after Attach with 'Eval'
- Close/Open panel
- Manually re-run initialization code, ignoring prior initialization

```