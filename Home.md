### Jeske's notes on Scanning

* [[Resetting TWAIN]]
* [[Child Processes]]

My interest is in non-blocking scan UI with incremental progress. Where you can work with the main app while it's scanning.

It seems the only way to guarantee this is to run the scanner in a separate process.. since these scanner drivers always seem to want to run in the UI thread so they can popup dialogs and such.

### Child Processes

The child process and main process will have to communicate via IPC. Ideally, the scan data should be provided via shared memory, mostly to cut down on memory consumption. The simplest way to communicate between the processes is probably .NET remoting.

* https://stackoverflow.com/questions/3342941/kill-child-process-when-parent-process-is-killed
* https://www.codeproject.com/Articles/14791/NET-Remoting-with-an-easy-example
* https://stackoverflow.com/questions/837488/how-can-i-get-the-applications-path-in-a-net-console-application
  * AppDomain.CurrentDomain.BaseDirectory

### Twain community patches

Patches to include:
* https://github.com/tmyroadctfig/twaindotnet/compare/master...vincenormand:patch-2
* https://github.com/tmyroadctfig/twaindotnet/compare/master...ijourneaux:master
* this is not a good patch, but is this splitting something that happens?
  * https://github.com/takamin/twaindotnet/commit/9a40a12768e1407a7e2e18018848e4afa9f0f3d8

### Twain

I have incremental progress working by adding memory buffer transfers to the twaindotnet library. This provides incremental status, but it's still locking the message pump. It looks easy to at least process a few message pump messages in between buffers, but if the twain memory buffer calls have to happen on the main thread the Application UI is not going to be "responsive". 

### Wia

Another option is to use the low-level WIA COM interface, which supports callback-based streaming transfers. It appears to still be a blocking call, but perhaps it can be called in a background thread?

* Overview Tutorial (for WIA 1.0)
  * https://msdn.microsoft.com/en-us/library/windows/desktop/ms629859(v=vs.85).aspx
* WIA device enumeration
  * https://msdn.microsoft.com/en-us/library/windows/desktop/ms629852(v=vs.85).aspx
  * https://msdn.microsoft.com/en-us/library/windows/desktop/ms629854(v=vs.85).aspx
  * https://msdn.microsoft.com/en-us/library/windows/hardware/ff552739(v=vs.85).aspx
* WIA 2.0 streaming data transfer
  * https://msdn.microsoft.com/en-us/library/windows/desktop/aa359866(v=vs.85).aspx
* IWiaDataTransfer::idtGetBandedData
  * https://msdn.microsoft.com/en-us/library/windows/desktop/ms630151(v=vs.85).aspx


### Mac

Looks like MacOS has dropped TWAIN support. Instead on Mac you have to use ImageKit and ImageCaptureCore. [see docs](https://developer.apple.com/library/content/documentation/Carbon/Conceptual/ImageCaptureServicesProgrammingGuide/02Overview/02Overview.html)
