# Basic Architecture
The individual connectors all extend the main Connector class, which implements some functionality shared by all connectors, such as creation of the directory into which source code will be copied (checked out) from the SCM.
The connector itself (the subclass of Connector) performs the SCM operation and invokes a ProjectCreator which dynamically determines how to invoke Protex analysis scans.  There are currently two implementations:

* LocalProjectCreator - An implementation for invoking Protex analaysis via the SDK.
* RemoteProjectCreator - An implementation for invoking Protex analysis via the embedded BDS plugin.