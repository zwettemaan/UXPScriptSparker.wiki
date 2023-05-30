DRY (Don’t Repeat Yourself): Extensive code sharing between UXPScript/ExtendScript/CEP/Node
Shared Service Modules: transparently call across divides into services provided in server, ExtendScript or CEP JavaScript code.
– allow ExtendScript to call Node/JS functions
– allow server-based code running in an iframe to call ES functions
– …
Efficient debugging, e.g.
– how to debug the startup code for a panel
– in a single debug session, debug ExtendScript, CEP JavaScript and browser-side JavaScript, all at the same time. This technique only applies to some Creative Cloud apps.
Server-based panel UI for easy updating: move the UI code from locally stored ZXP into server-stored scripts. Run the panel UI from an iframe served from a remote host.
Test-driven code: write self-testing code
Write defensive, self-debugging code by adding debug instrumentation
CEPSparker: hit the ground running and generate full-fledged starter code for an extension for any of the Creative Cloud apps.
JSInterface – the counterpart to CSInterface: Tap the full power of Node/JS from ExtendScript. Make asynchronous calls from ExtendScript into Node/JS.
Mix and match ExtendScript, CEP JavaScript and UXPScript
Efficient logging
If there is interest:

Writing ExtendScript DLLs: how to easily enhance ExtendScript with C++.
TypeScript-enabled CEP development
Transmogrifying InDesign EPUB output
Interesting stuff you can do with InDesign IDML files