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