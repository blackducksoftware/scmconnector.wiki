## Version 1.5.0 (Released: 10/21/2015)

* Open sourced.

## Version 1.4.13 (Released: 9/2/2015)
Bug Fixed:
* TFS Connector: When checking for existence of workspace, only check the specified Collection, not the entire repository. (The originally functionality would fail if the user did not have access to other Collections on the server.)
* TFS Connector: Correctly handle quotes in config values, enabling them to contain spaces (if enclosed in quotes). The fix was tested specifically for view names containing spaces, but it should work for other TFS values as well.

## Version 1.4.12 (Released: 7/13/2015)
Bug Fixed:
* TFS Connector: Correctly handle encrypted TFS passwords.

## Version 1.4.11 (Released: 6/23/2015)
Enhancement:
* Ability to specify in the configuration the location of the email template file.
* Increased control over when the utility sends the post-scan notification email.
* Added Pending Review File Count to notification email.

## Version 1.4.10 (Released: 6/12/2015)
Enhancement:
* Eliminated the requirement that server file access be enabled on the Protex server.

## Version 1.4.9 (Released: 6/11/2015)
Enhancement:
* Added Rapid ID count to summary email (and, if skip.email.if.no.deltas=true, the decision to send or skip the email).
* Support up to 1,000 configured connectors (the limit had been 15).
Bugs Fixed:
* When skip.email.if.no.deltas=true, email was not sent when there were only negative deltas.

## Version 1.4.8 (Released: 5/26/2015)
Enhancement:
* Support for user-defined variable substitution in scan results email.

## Version 1.4.7 (Released: 4/28/2015)
Enhancement:
* Passwords can be plain text, or automatically encrypted.

## Version 1.4.6 (Released: 3/16/2015)
Enhancement:
* New config property skip.email.if.no.deltas. If true: When a delta scan finds no changes, no email is sent.
Bugs Fixed:
* When aggregate.san=true, the "Code Repository Path" value in the emailed results now includes all paths included in the project (vs. only the path from the last connector).

## Version 1.4.5 (Released: 9/16/2014)
Bugs Fixed:
* Fixed bug causing analysis to fail when the SCM Connector and Protex were running on the same machine.

## Version 1.4.4 (Released: 9/11/2014)
Bugs Fixed:
* Eliminated all logging that wrote passwords into the log file

## Version 1.4.3 (Released: 9/2/2014)
Bugs Fixed:
* Fixed the ReadMe file, which contained the wrong content in the version 1.4.2 zip file.

## Version 1.4.2 (Released: 7/18/2014)
Enhancements:
* Added support for Protex 7.
Bugs Fixed:
* Perforce connector: Restored support for clients with multiple client workspace view mappings.

## Version 1.4.1 (Released: 6/24/2014)
Enhancements:
* New property perform.aggregate.scan. If set to true: Protex analysis will be performed only once, after the last SCM connector sync.
Bugs Fixed:
* Restored support for specifying configuration parameters via environmental variables.

Note regarding Protex 7 support: While the majority of SCM Connector 1.4.1 functionality works with Protex 7, the SCM Connector must be upgraded to version 1.4.2 or later for the custom report capability to function.

## Version 1.4.0 (Released: 6/17/2014)
Enhancements:
* Git: Added support for checking out by branch, using the new configuration property connector.x.branch.
* Git: Added support for checking out by tag, using the new configuration property property connector.x.tag.
* Git: Added support for checking out by SHA-1 value, using the new configuration property connector.x.sha.
* Added support for generating custom reports whose format is driven by an Excel template, using the new configuration properties connector.x.report_filename and connector.x.report_template_name.
* Restored support for comma-separated lists of email addresses in the smtp.to property value.

## Version 1.3.2 (Released: 5/8/2014)
Internal changes.

## Version 1.3.1 (Released: 2/4/2014)
Bugs Fixed:
* File system connector: Null pointer exception during checkout.
* Mercurial connector: Required adjusting the value of the repositoryPath property after the initial checkout, to point to the module subdirectory.
* Subversion connector was always doing a full checkout. To save time, the connector now does an update when possible.

Other changes:
* The configuration property protex.uri has changed to protex.server.name.
* The configuration property protex.username has changed to protex.user.name. 
* Mercurial connector: Can now provide a username and password in the configuration properties file.
* Subversion connector: No longer requires that an SVN command line client be installed.
* An example configuration properties file is now included in the deliverable package. 

## Version 1.3 (Released: 11/22/2013)
Bugs Fixed:
* GIT connector was unable to sync effectively, this has been reworked.
* Perforce connector failed when location and path information was improperly setup.  This has been simplified to now rely on specified 'client' name.

Other changes:
* Tool now shipped with executable for both Windows and Linux, no longer run via jar command.
* Several property names have been changed to become more uniform across connectors.
* FileConnector has been simplified to now only have: repositoryURL and root 
* PerforceConnector no longer requests: view, basepath and root and instead uses 'client'
* PerforceConnector now takes fingerprint property to connect with SSL servers.
* The property: protex.is_local has been removed.  The tool now automatically determines where the application is being run.
* Command line arguments have all been removed and replaced with only one: location of the configuration file.
* The property: 'total_connectors' has been removed.  Connectors can now start at any numbers and need not follow a particular order. 