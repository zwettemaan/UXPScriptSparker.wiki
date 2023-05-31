Extensive logging infrastructure is a powerful tool when it comes to diagnosing and debugging. 

Unless this is set up propery properly from the start of the project, it gets often dropped by the way-side. 

Instead some 'ad-hoc' logging statements might then get plastered into the code when some problem emerges. 

Having been caught out too many times in my past, I now will always _first_ make sure logging infrastructure is part of the project. 

Both meta-projects contain logger modules which support typical things like log levels, log-to-console and log-to-file. Extensive logging also goes hand-in-hand with defensive code: your code should _never_ fail silently. If anything is wrong or odd, emit a log entry.

Caveats: don't emit logging from functions that are used by the logging framework (e.g. don't log from the 'write-to-logfile' method).

# Log method context

The logging infrastructure in the meta-projects will deduct the name of the current method so we never need to mention the name of the method. 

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

When functions are exported, I use the function name twice:
```
UXES.someNamespace.someFunction = function someFunction() {
...
}
```

The first `someFunction` is the name of the method in the namespace. The second `someFunction` is what makes the `arguments` trick in the logging statements work - e.g. `UXES.logEntry(arguments)` will use that second `someFunction` to emit the name of the current method.

# Log Entry, Log Exit

I also am a strong advocate of consistent logging of entry and exit into and out of methods. 

Often I need to debug a situation where I cannot use a debugger tool, and switching on entry/exit logs is one way I can still figure out what is going on.

This needs to be done from the start of the project and religiously adhered to.

The SparkerConfig app has an option to disable/enable log entry/log exit statements; I strongly recommend this be turned on.

Example:

https://github.com/zwettemaan/InDesignBrot/blob/main/InDesignBrot_helpers/shared/utils.js#L11

# Debugging Bottlenecks

The logEntry and logExit methods are also very handle bottlenecks for debugging. 

I often write little additional bits of code inside the `logEntry` or `logExit` code to detect a certain circumstance, and call `debugger` when the condition arises.