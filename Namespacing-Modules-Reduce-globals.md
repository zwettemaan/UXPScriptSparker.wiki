To reduce the footprint in the global space, I use a namespacing approach. 

Node.js and UXPScript also can use modules, but those do not work well in ExtendScript. 

Instead I am using a more primitive namespacing approach that works in ExtendScript too.

All framework functions, settings, constants are accessible as members of a JavaScript object that functions as a namespace.

This reduces the chances of clashes between names. 

The SparkerConfig app allows customizing the namespace used. I tend to use a 4-letter code for the global namespace for the framework.

UXPScriptSparker uses `UXES` by default. You can keep this or change this, as desired.