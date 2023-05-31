Both meta-projects come with pre-made VSCode workspace files. 

In VSCode, select _File - Open Workspace from File..._ and navigate into the ColoredTextFrames/VSCode directory, then open the `ColoredTextFrames.code-workspace` file. Trust the authors when asked the question.

That will also give you a one or more pre-made ExtendScript debug configurations. 

There is one config in UXPScriptSparker, and there are multiple useful debug configs in the CEPSparker meta-project.

When running an ExtendScript debug configuration, as soon as you hit the 'Play' button, you need to bring the InDesign application to the foreground (e.g. use Command-Tab or Alt-Tab). 

For some reason, ExtendScripts don't run well in InDesign Desktop unless the application is frontmost. 