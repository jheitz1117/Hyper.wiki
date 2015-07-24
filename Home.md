#Overview
HyperNet is a framework for developing networks of intercommunicating services, called HyperNodes, that share a common interface.

###Easily Extensible

Through the use of [[extensibility points|extensibility index]], developers can write extensions to customize HyperNodes to do whatever is necessary to achieve their goals.

###Unleashed Service Hosting

Host a HyperNode in any environment, including Windows Services, IIS, and console apps for development. No hosting limits are assumed so that you retain complete control over all aspects of your service. Check out the Hyper.Hosting namespace for our built-in hosting wrapper designed to ease the burden of self-hosting.

###Rapidly Expose Your API

If you're looking to expose an API quickly without the overhead of having to design a new architecture, consider developing the back-end functionality using custom modules in a HyperNode. Then simply forward your public web service API methods to the corresponding HyperNode extension, and voila!

###Advanced Trace Logging

HyperNodes give you unprecedented control over run-time trace logging. Through one of the extensibility points supported by HyperNodes, developers can create custom loggers that can send logs anywhere, including REST services, databases, physical files, console windows, or just about anywhere else. Furthermore, building advanced trace logging into the core of every HyperNode was not the only design goal. Developers have access to an intuitive logging API from their extensions, and developer logs are treated as first-class citizens in the HyperNode logging system. Never suffer from run-time code guessing again. Take advantage of HyperNode trace logging and gain complete knowledge of how your production systems are behaving. See our [[troubleshooting guide||troubleshooting-hypernodes]] for more information on run-time trace logging.