### Child Processes

The child process and main process will have to communicate via IPC. Ideally, the scan data should be provided via shared memory, mostly to cut down on memory consumption. The simplest way to communicate between the processes is probably .NET remoting.

We need to:

* Find the application path to launch the remote worker
  * https://stackoverflow.com/questions/837488/how-can-i-get-the-applications-path-in-a-net-console-application
  * AppDomain.CurrentDomain.BaseDirectory
* Make sure the remote worker is killed when we die
  * https://stackoverflow.com/questions/3342941/kill-child-process-when-parent-process-is-killed
* Talk to the remote worker
  * https://www.codeproject.com/Articles/14791/NET-Remoting-with-an-easy-example
* "Contain" the main window of the remote worker
  * https://stackoverflow.com/questions/758494/how-can-i-run-another-application-within-a-panel-of-my-c-sharp-program
* Find out when the remote worker pops up a TWAIN dialog (to highlight and keep it ontop of our application)
  * https://stackoverflow.com/questions/7268302/get-the-titles-of-all-open-windows

#### Debugging

The main application compiled in DEBUG should not auto-launch the child process. Instead it should show a worker connection status UI and attempt to connect to a "well known port" for the worker. This will enable us to launch one or both parts of the application under a debugger. 
