### Jeske's notes on Scanning

* [[Resetting TWAIN]]
* [[Child Processes]]
* [[Available Scan APIs]]

My interest is in non-blocking scan UI with incremental progress. Where you can work with the main app while it's scanning.

It seems the only way to guarantee this is to run the scanner in a separate process.. since these scanner drivers always seem to want to run in the UI thread so they can popup dialogs and such.


### Twain community patches

Patches to include:
* https://github.com/tmyroadctfig/twaindotnet/compare/master...vincenormand:patch-2
* https://github.com/tmyroadctfig/twaindotnet/compare/master...ijourneaux:master
* this is not a good patch, but is this splitting something that happens?
  * https://github.com/takamin/twaindotnet/commit/9a40a12768e1407a7e2e18018848e4afa9f0f3d8

