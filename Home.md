### Jeske's notes on Scanning

My interest is in non-blocking scan UI with incremental progress. Where you can work with the main app while it's scanning. It seems the only way to guarantee this is to run the scanner in a separate process.. since these scanner APIs (Twain/WIA) always run in the UI thread because they reserve the right to popup UI dialogs -- even when you request they don't. 

* [[Child Processes]]
* [[Resetting TWAIN]]
* [[Available Scan APIs]]
* [[Review of Windows Scan Software]]
* [[ScanSimple TODO]]

### Twain community patches

If I start doing more work on twaindotnet, these are patches I should consider merging in:

* https://github.com/tmyroadctfig/twaindotnet/compare/master...vincenormand:patch-2
* https://github.com/tmyroadctfig/twaindotnet/compare/master...ijourneaux:master
* this is not a good patch, but is this splitting something that happens?
  * https://github.com/takamin/twaindotnet/commit/9a40a12768e1407a7e2e18018848e4afa9f0f3d8

