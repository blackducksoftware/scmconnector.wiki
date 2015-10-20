## Main class

com.blackducksoftware.tools.scmconnector.core.ConnectorRunner

## Configuration Class

com.blackducksoftware.tools.scmconnector.core.ConnectorConfig

## Design Overview

The Main class is ConnectorRunner. The processConnectors() method loops through the configured SCM connectors, invoking the SCM connector to check out the source code (from the SCM), and invoking its ProtexRunner to perform the Protex operations (creating the project if it does not already exist, and scanning the source code). 
Each SCM connector extends the Connector class, which implements some functionality shared by all connectors, such as managing the directory into which source code will be copied (checked out) from the SCM.

The SCM-specific connector (a subclass of Connector) performs the SCM operations (often via a CommandLineExecutor, which invokes a command line client). There is a mock CommandLineExecutor for unit testing SCM Connectors (see GitTest.java as an example).

ProtexRunner uses a ProjectCreator to talk to Protex. It uses one of two implementations of ProjectCreator, depending on whether or not it is running on the Protex server:

* LocalProjectCreator - An implementation for invoking Protex analysis locally via the SDK.
* RemoteProjectCreator - An implementation for invoking Protex analysis remotely via the protex plugin integration.

## Unit Tests

Prior to being open sourced, the automated testing of this utility relied heavily on integration tests. To avoid burdening the open source project with dependencies on a Protex test server and several SCM test servers, those
integration tests have been moved out of the open source project, leaving behind a need for unit tests.

The best approach to unit testing for a given SCM Connector probably depends on how that SCM Connector is implemented. Two different approaches have been used in the existing unit tests:

1. For connectors that invoke a command line client executable: Pass in (via constructor argument) a mock CommandLineExecutor (perhaps MockCommandLineExecutor or a more specialized subclass of it) and use it to verify
that the connector executes the expected SCM Commands. Examples of this approach: GitConnectorTest, TeamFoundationConnectorTest, SubversionConnectorTest. This
approach could also be used for the Mercurial connector.
1. For connectors that call a client library to interact with the SCM (and interfaces do not exist for all client library classes used): Mock the client library objects using mockito. An example of this approach: CVSConnectorTest. To prepare the Connector for this: Construction of client library objects probably needs to be moved to one-line object creation methods as described [here](https://code.google.com/p/mockito/wiki/MockingObjectCreation) under "Pattern 1 - using one-line methods for object creation".