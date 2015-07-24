#Troubleshooting Guide
Troubleshooting your HyperNodes is a matter of taste, but HyperNodes give you a good head start right out of the box. With built-in task tracing and activity caching, all you have to do is turn on the features in the configuration and you'll immediately be able to see what's going on. Additional control and information can be obtained by implementing your own HyperNodeActivityMonitor to record trace logs.

##Requesting a Task Trace
Task traces are always available in the response object you get from any HyperNode. The task trace is empty by default, but if you set the ReturnTaskTrace flag in the request message, the collection will be populated with trace logs as the request is processed. The task trace will appear to behave a little differently depending on the other option flags you use. In reality, it's really doing the same thing, but some option flags will prevent the task trace from being as complete as it could be. It is recommended for this flag to be false in production code to improve speed and efficiency. The task trace can be requested on a per-call basis to aid in filtering out irrelevant trace data.

#####Concurrent Message Processing
When the RunConcurrently option flag is set in a HyperNode message request, the command specified in the message will execute in a child thread rather than in the main thread. This allows the HyperNode to respond immediately to the message, but the trade off is that the task trace is incomplete because the child thread may still be running by the time the HyperNode finishes processing the request. When running concurrently, a better troubleshooting option is to use the built-in activity cache. The activity cache is covered later in this guide.

#####Synchronous Message Processing
When the RunConcurrently option flag is **not** set in a HyperNode message request, the command specified in the message will execute in real-time on the main thread blocking execution until the command finishes processing. Because the HyperNode waits for the command to finish processing before returning to the caller, the main thread can track all activity that occurs during the entire lifetime of the call. When the response is finally returned to the caller, the task trace is much more complete.

##Using the Activity Cache