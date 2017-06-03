### Jeske's notes on Scanning

My interest is in non-blocking scan UI. 

### Twain

I have this semi-working on the twain driver. It provides incremental status, but it's still locking the message pump. It looks easy to at least process a few message pump messages in between buffers, but it appears it still has to happen on the main thread.

### Wia

Another option is to use the low-level WIA COM interface, which supports callback-based streaming transfers.

* Overview Tutorial (for WIA 1.0)
  * https://msdn.microsoft.com/en-us/library/windows/desktop/ms629859(v=vs.85).aspx
* WIA device enumeration
  * https://msdn.microsoft.com/en-us/library/windows/desktop/ms629852(v=vs.85).aspx
  * https://msdn.microsoft.com/en-us/library/windows/desktop/ms629854(v=vs.85).aspx
  * https://msdn.microsoft.com/en-us/library/windows/hardware/ff552739(v=vs.85).aspx
* WIA 2.0 streaming data transfer
  * https://msdn.microsoft.com/en-us/library/windows/desktop/aa359866(v=vs.85).aspx

### Mac

Looks like MacOS has dropped TWAIN support. Instead on Mac you have to use ImageKit and ImageCaptureCore. [see docs](https://developer.apple.com/library/content/documentation/Carbon/Conceptual/ImageCaptureServicesProgrammingGuide/02Overview/02Overview.html)
