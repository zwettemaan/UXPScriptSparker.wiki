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