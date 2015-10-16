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

Prior to being open sourced, the automated testing of this utility relied heavily on integration tests. In order
to avoid burdening the open source project with dependencies on Protex and SCM test servers, those
integration tests have been moved out of the open source project, leaving behind a need for unit tests.

The GitConnector and TeamFoundationConnector have a few unit tests for the SCM functionality, made possible by a constructor that enables the caller to provide the executor object (that will execute SCM commands). This
approach could be used for other SCM Connectors that use CommandLineExecutor (the SVN Mercurial connectors).