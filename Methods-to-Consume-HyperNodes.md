I've thought of three ways to expose command modules to be consumed by clients:

1. Inherit HyperNodeClient and add custom methods, which simply wrap a call to ProcessMessage().
This is good when the service is self-hosted and is only ever consumed over an internal intranet.
Client applications can simply reference the client library (aka. the contract library) and utilize the client class derived from HyperNodeClient.
  1. Hides both the service and its associated contracts from the Internet.
  2. Adding new command modules to the service does not require a corresponding new method to the client. The client can wait to be updated until the service is stable.
  3. Updates to the request and responses classes for any particular command module distribute automatically to any solution that includes the contract library. Whenever changes are made to the request or response objects, all that is required is for each affected solution to be rebuilt.
2. Inherit IHyperNodeService and add new methods that simply delegate to ProcessMessage(). Then expose using standard WCF metadata exchange and add service references to client applications.
  1. This method is untested, so all thoughts on it are hypothetical at this point.
3. Create a separate, independent WCF service that forwards calls to a self-hosted HyperNode.
This method is good for external facing services. It allows you to expose only exactly what you want and hide all internal details about the services and contracts.
  1. This method works extremely well. Furthermore, multiple external-facing WCF services can consume the same internal service if necessary, and each can expose different functionality as required.

When choosing whether to inherit HyperNodeClient or IHyperNodeService, determine how much control you need over the requests and what should be exposed as well as whether you'd prefer to reference projects and DLLs or add service references.