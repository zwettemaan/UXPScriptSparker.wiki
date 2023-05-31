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
