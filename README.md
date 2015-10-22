# SCM Connector Utility

## IMPORTANT Note for Version 1.5.0

As you migrate to version 1.5.0 from any previous version, you must make the following change in each of your existing SCM Connector utility configuration files:

 1. Find each occurrence in the file of a property named ```connector.<N>.class``` (where ```<N>``` is a number).
 1. In the property value, replace "com.blackducksoftware.proserv.integrations" with "com.blackducksoftware.tools.scmconnector.integrations". For example: 

        connector.0.class=com.blackducksoftware.proserv.integrations.git.GitConnector

    becomes:

        connector.0.class=com.blackducksoftware.tools.scmconnector.integrations.git.GitConnector

## Description

The Protex SCM Connector is a versatile utility designed to interact with many popular source code management systems while automatically invoking Protex job creation and scanning.

There are two primary use cases:

1. The utility checks the source code out of your Source Code
    Management System to your file system, creates a Protex project for
    it (if it does not already exists), and scans the checked-out source
    code. 
1. The source code is already on your file system, and the
    utility scans it there. In this case, the utility skips the SCM part
    of the operation, but proceeds with Protex job creation and
    scanning.

The supplied config.properties allows the user to control the following functions:

1. Which SCM Connector to utilize 
1. Protex server information.
  a. Create a new Protex project
  b. Clone an existing Project project
1. Set up email notifications to alert the user when the job is completed.
1. (Optional) Template project, to use as the starting point for each Protex project created (the utility clones the template project to create the new project. This is useful when there are project-specific settings (directories to exclude, etc.) that you want inherited by all created projects.
1. (Optional) Report template, format, and output file.

## Setup

The tool is driven exclusively by the user supplied configuration property file.  The details of the property file and how it should be configured can be found below. 

## JVM Support

The password encryption / decryption feature has been tested on Oracle JVMs only. Correct operation on IBM JVMs cannot be guaranteed at this time.

## Usage

Run the utility by executing the batch or shell script executable inside /bin.  

	SCMConnector <location of your configuration properties file>

If, on Windows, you receive the error “The input line is too long. The syntax of the command is incorrect.”, you can work around this problem using one of the following two approaches:

1. Move the SCM Connector files to a directory that has a shorter path, and run it from there.
2. Instead of executing the bin\SCMConnector.bat file, execute the java command directly. For example: 

	java -cp lib\* com.blackducksoftware.proserv.core.ConnectorRunner config_example.properties

## Email Notification

### Email Control

When configured to perform a Protex scan (analysis) of the source code retrieved from the SCM, the utility will optionally send an email that contains a summary of the scan results.

Whether or not the utility sends the email depends on:

1. Whether or not a scan is requested. The utility sends (at most) one email per scan. If a scan is not requested, no email will be sent regardless of whether conditions 2 and 3 are met.
1. Whether or not the smtp properties (the properties with the "smtp" prefix described below) are configured. If the smtp properties are not configured, no email will be sent regardless of whether condition 1 and 3 are met.
1. Whether or not any of the active email rules (configured via the "email.trigger.rules" property) are triggered. The supported rules are:
* ALWAYS (the default): if configured, or if the "email.trigger.rules" property is not set, the utility will send email after every scan.
* ANY_DELTA: if configured, will send email if any delta value != 0.
* NEW_PENDING_ID: if configured, will send email if any pending ID delta value is > 0.
* NEW_RAPID_ID: if configured, will send email if the RapidID delta count is > 0.
* NEW_FILE: if configured, will send email if the File delta count is > 0.
* NEVER: if configured, will never send email. Overrides any other rules.

A maximum of one email is sent, even if multiple rules are triggered.

The property skip.email.if.no.deltas is obsolete as of version 1.4.11, and must not be set.

### Email Content

The content of the email is driven by an email template file. The email template file is an XML with a root element ```<email>``` that has the following child elements:

	<from>: The sender's email address. 
	<to>: The recipient's email address. 
	<subject>: The subject line.
	<style>: The style to apply to the email body.
	<body>: The email body.

Variable references (```${varname}```) that appear in the email template file are substituted during pre-processing. These values fall into two categories:

* Pre-defined variables whose values are provided by the SCM Connector utility. These variables can be found in the default template file (properties/notifications.xml), and represent email delivery details (from address, to address) and Protex project and analysis result details.
* User-defined variables, whose values are provided in the configuration file (see below).

The properties/notifications.xml file can be customized. If you customize the default file (properties/notifications.xml), you may need to merge your changes into newer versions of properties/notifications.xml when you upgrade the SCM Connector utility. You can also configure the utility to read the email template from a different file, specified by setting the email.content.file.path configuration file property. Using this approach, different users can share the SCM Connector installation yet configure the email template differently.

You can set user-defined variables in the configuration file, and reference those user-defined variables in properties/notifications.xml. 

To define and set a user-defined variable, add a pair of properties similar to the following to the configuration file:

	notification.substitution.0.variable=department
	notification.substitution.0.value=Engineering

To add additional user-defined variables, add additional property pairs, incrementing the numeric value that follows "notification.substitution" in the property names for each pair.

To reference that user-defined variable in properties/notifications.xml, include a reference similar to the following:

	... ${department}...

In this example, the text "Engineering" will appear in the generated email in place of "${department}".

## Configuration File 

### Configuration File Syntax

The SCM Connector configuration file is an EProperties file. EProperties files support Java properties syntax plus some extensions. 

### Java Properties Syntax

The rules for Java properties files are as follows:

* Entries are generally expected to be a single line that assigns a value (a string) to a property. For example:

	propertyName=propertyValue

* White space that appears between the property name and property value is ignored, so the following are equivalent.

	name=Mary
	name = Mary

* White space at the beginning of the line is also ignored.
* Lines that start with the comment character (#) are ignored. Blank lines are also ignored.
* The property value is generally terminated by the end of the line. White space following the property value is not ignored, and is treated as part of the property value.
* A property value can span several lines if each line is terminated by a backslash (‘\’) character. For example:

	targetCities=\
	Detroit,\
	Chicago,\
	Los Angeles

	This is equivalent to targetCities=Detroit,Chicago,Los Angeles (white space at the beginning of lines is ignored).

* The characters newline, carriage return, and tab can be inserted with characters \n, \r, and \t, respectively.
* The backslash character must be escaped as a double backslash. For example:
path=c:\\docs\\doc1
* UNICODE characters can be entered as they are in a Java program, using the \u prefix. For example, \u002c.

### EProperties Syntax Extensions

Because they are EProperties files, SCM Connector configuration files support all of the capabilities described under Java Properties Syntax above, plus extensions provided by EProperties. 

EProperties documentation can be found [here](https://eproperties.googlecode.com/svn/docs/1.1.1/manual/index.html).

An EProperties extension that may be useful is the ability to reference environment variables.

#### Referencing Environment Variables from the Configuration File

To enable environment variable references, add the following line near the top of your configuration file:

	envvars=[method://java.lang.System.getenv()]

To set a property to the value of an environment variable, set it to ```${envvars->env_var_name}```, where "env_var_name" is the name of the environment variable. For example you could set the connector.0.root property to the value of an environment variable named SVNFolder as follows:

	connector.0.root=${envvars->SVNFolder}

If you use a variable reference to set a password (either protex.password or connector.x.password), then you probably want to add the ```<prefix>.password.isencrypted=false``` property for that password. See the Password Encryption section.

### Password Encryption

Configuration files can contain several passwords, configured via properties of the form:

	<prefix>.password=<value>

Possible values for <prefix>: protex, smtp, connector.<n>

Passwords are entered in plain text, and then (usually) automatically encrypted in-place by the SCM Connector utility the next time it reads the configuration file. When creating a configuration file, set the value of each password to the password in plain text. The first time the utility reads the file, if the property ```<prefix>.password.isencrypted``` is not present, it will encrypt the password and insert the property ```<prefix>.password.isencrypted=true```. To change the password, remove the ```<prefix>.password.isencrypted``` property, and set ```<prefix>.password``` to the password in plain text. To tell the utility to leave the password as plain text, insert 
	<prefix>.password.isencrypted=false.

## Troubleshooting Tips

The most common SCM Connector utility problems are caused by either incorrect configuration, or by problems that block the underlying operations performed by the utility (SCM checkout, Protex project creation, Protex analysis). To troubleshoot these types of issues:

* Double check the contents of the configuration file against this documentation.
* If the SCM checkout operation is not working, be sure you can perform the same SCM operation in the same environment using the SCM command line client directly.
* If the Protex project creation or analysis operation is not working, be sure you can perform the same Protex operation as the same user (as specified in the configuration file) using the Protex web interface.

### Other non-SCM-specific tips:

* If, on Windows, you receive the error “The input line is too long. The syntax of the command is incorrect.”, you can work around this problem using one of the following two approaches:

1. Move the SCM Connector files to a directory that has a shorter path, and run it from there.
2. Instead of executing the bin\SCMConnector.bat file, execute the java command directly. For example: 

	java -cp lib\* com.blackducksoftware.proserv.core.ConnectorRunner config_example.properties

* If you are using variable references in your configuration file (see the Referencing Environment Variables from the Configuration File section) and are getting a null pointer exception, it may mean that the variable is not set.

### SCM-specific troubleshooting tips:

Git, using ssh protocol with public/private key: If the Git operation seems to hang, it is possible that SSH did not find a private key recognized by the server, and has prompted for, and is waiting for, a password. To test this, execute the ssh command directly with "-v -v -v" verbose options.

## Global Properties

Required:

* **protex.server.name**: URL to access Protex server. Example: https://myserver.mydomain.com. If you omit the protocol prefix (https:// or http://), the SCM Connector will try to use https. Therefore, if the protocol is http, the protocol prefix (http://) is required. If the protocol is https, the protocol prefix (https://) is optional.
* **protex.user.name**: username to login to Protex server
* **protex.password**: Protex user password. See the Password Encryption section above.
* **protex.run_rapidid**: boolean value (true or false) indicating whether to enable Rapid ID for the project

Optional: 

* **protex.password.isencrypted**=false: add this property if you want the protex password to be left in plain text (otherwise it will be encrypted).
* **smtp.address**: hostname of the SMTP server to send email notifications for analysis completion and error conditions
* **smtp.from**: FROM email address appearing in the email notifications
* **smtp.to**: recipient(s) of the email notifications: a comma-separated list of email recipients
* **smtp.protocol**: optional parameter, defaults to "smtp" but can be changed to "smtps"
* **smtp.port**: optional parameter, defaults to "25"
* **smtp.user_auth**: optional parameter, defaults to "false". Specifies whether SMTP requires authentication
* **smtp.username**: username when SMTP authentication is used
* **smtp.password**: SMTP authentication password. See the Password Encryption section above.
* **smtp.password.isencrypted**=false: add this property if you want the smtp password to be left in plain text (otherwise it will be encrypted).
* **email.content.file.path**: file path of the email template file. Default: properties/notifications.xml
* **email.trigger.rules**: a comma-separated list of rules (no whitespace). Default: ALWAYS. Supported rules: 
 * ALWAYS (the default): if configured, or if the "email.trigger.rules" property is not set, the utility will send email after every scan.
 * ANY_DELTA: if configured, will send email if any delta value != 0.
 * NEW_PENDING_ID: if configured, will send email if any pending ID delta value is > 0.
 * NEW_RAPID_ID: if configured, will send email if the RapidID delta count is > 0.
 * NEW_FILE: if configured, will send email if the File delta count is > 0.
 * NEVER: if configured, will never send email. Overrides any other rules.
* **protex.home_directory**: Location of where Protex looks for sources, only used if running the tool on the same host.  Otherwise ignored.  Default: /home/blackduck
* **perform.aggregate.scan**:
 * If omitted or set to false: A Protex analysis will be performed for each connector specified in the configuration file for which the property connector.x.new_project_name is set.
 * If set to true: Protex analysis will be performed only once, after the last SCM connector sync. This can be used to aggregate files from multiple SCM repositories into a single directory, and then scan them. To do this, be sure to set all connector.x.root properties to the same value, so the source files from all of the repositories will be written into the same directory. The Protex project used for the scan will be the value of the last (highest value of x) connector.x.new_project_name property.
 * In versions 1.4.1 through 1.4.5: In order for this feature to work correctly, the connectors must be numbered starting from 0 without any skipped connector numbers. While this is not a requirement for the SCM Connector in general, it is required for this feature to work correctly in all versions between 1.4.1 and 1.4.5 inclusive. If any connector numbers are skipped, the source code will be checked out, but no project creation/analysis will occur. 
* **notification.substitution.**```<i>```**.variable**,
* **notification.substitution.**```<i>```**.value**:
 * By specifying pairs of notification substitution variables/values AND customizing the file properties/notifications.xml, you can customize the analysis summary notification email body. You can specify as many variable/value pairs as you need, substituting ```<i>``` in the property names above with a zero-based index. The index values must be sequential (no gaps) starting at 0. Use the 
```notification.substitution.<i>.variable``` property to specify a variable name, and the ```notification.substitution.<i>.value``` property to specify its value. Then insert a reference to that variable into notification.xml in the form ```${<variablename>}```. For example, you could put the following in your config file:

	notification.substitution.0.variable=department
	notification.substitution.0.value=Engineering
	notification.substitution.1.variable=team
	notification.substitution.1.value=Core Product
 
and then insert into the email body in notification.xml content such as the following:

	<p>This scan was performed for ${team} team within ${department}.</p>

When it generates email notifications, the utility will convert the content above to:

	<p>This scan was performed for Core Product team within Engineering.</p>

* **max.connector.index**: Set to the maximum connector index that the utility will look for in the configuration file. Default=1000.
* **protex.sdk.timeout**: The SDK timeout in milliseconds.
* **protex.sdk.cxf.children**: The Maximum Number of Child Elements value. Default is 50000.

## Connector Properties

Each connector has its own set of properties based on the SCM technology used. 

To distinguish between the number of connectors, each connector property is prefixed by connector.x.,  where x is a unique number per connector. 

The common properties for all connectors:

Required:

* **connector.x.class**: Specifies the SCM Technology used.

Possible values for connector.x.class:

1. com.blackducksoftware.tools.scmconnector.integrations.filesystem.FileSystemConnector
1. com.blackducksoftware.tools.scmconnector.integrations.cvs.CVSConnector
1. com.blackducksoftware.tools.scmconnector.integrations.ftp.FTPConnector
1. com.blackducksoftware.tools.scmconnector.integrations.git.GitConnector
1. com.blackducksoftware.tools.scmconnector.integrations.mercurial.MercurialConnector
1. com.blackducksoftware.tools.scmconnector.integrations.perforce.PerforceConnector
1. com.blackducksoftware.tools.scmconnector.integrations.subversion.SubversionConnector
1. com.blackducksoftware.tools.scmconnector.integrations.teamfoundation.TeamFoundationConnector
1. com.blackducksoftware.tools.scmconnector.integrations.nop.NOPConnector

* **connector.x.root**: The utility will checkout files from the SCM into this directory. (Exception: In the case of the NOPConnector, the source code must already be in this directory.) When the SCM Connector is running on the same machine as Protex, this must be a relative path. When the SCM Connector is running on a different machine, this path can be either relative or absolute. 

Optional:

* **connector.x.new_project_name**: the name of the Protex project to create for the scan of the SCM checkout. If omitted, this connector only performs the SCM checkout; no Protex project creation or analysis will be performed.
* **connector.x.project_template_name**: optional parameter to specify the name of the project you wish to clone.
If this property's value is set to a valid Protex project name, the SCM Connector utility will initialize the new Protex project by cloning the project named by this property. The clone operation will be performed with the following options enabled:
	* Include Assigned Users in Clone
	* Include Identifications in Clone

In addition, if the property copy.analysis.results.from.template is set to true, the following option will also be enabled during the clone operation:

	Include Analysis Discoveries in Clone

* **connector.x.furnished_by**: optional parameter to set the "Furnished By" property of the project
* **connector.x.source_code_url**: optional paramter to set the "Source Code URL" property of the project

### To generate a standard report (optional)

* **connector.x.report_template_name**: optional parameter to generate a Protex report post-scan. This property specifies the name of the Report Template, which determines which information to include in the report. Report Templates are defined in Protex under Tools > Policy Manager > Reports.
connector.x.report_filename: The file path/name of the generated report. The report format is indicated by the file extension:
 * For an HTML format report, specify a filename with a .html extension. 
 * For a Microsoft Excel format report, specify a filename with a .xls extension. This actually produces MS Office XML (Excel). Since the format is XML while the extension is .xls, as you open the file in Excel, you may get a dialog warning that the file format does not match the extension. You can click Yes on this dialog to open the file.
 * For a Microsoft Word format report, specify a filename with a .doc extension.
 * For an Open Document Format for Office Applications (ODF) format report, specify a filename with a .odt extension.

### To generate a custom report (optional)

* **connector.x.custom_report_template_filename**: optional parameter to generate a Protex report post-scan. This property specifies the file path to the Report Template file, an Excel (2007 or later) spreadsheet which contains one sheet per report section, and one column per report column.
* **connector.x.custom_report_filename**: The file path/name of the generated report. The report format is indicated by the file extension:
 * For an Microsoft Excel format (.xlsx) report, specify a filename with a .xlsx extension. 
 * For a Comma Separated Values (CSV) format report, specify a filename with any extension other than .xlsx.

During report generation, each sheet will be populated with data from the corresponding Protex report section. Sheet names are not case-sensitive, but the underscores are important. Valid report section names (template sheet names):

 * Summary
 * Analysis_Summary
 * Bill_Of_Materials
 * Potential_Bill_Of_Materials
 * IP_Architecture
 * Licenses_In_Effect
 * License_Conflicts
 * Obligations
 * File_Inventory
 * Identified_Files
 * Excluded_Components
 * String_Searches
 * String_Search_Hits_Pending_ID
 * String_Search_Patterns
 * Dependencies_All
 * Dependencies_Java_Import_Statements,
 * Dependencies_Java_Package_Statements
 * Dependencies_Non_Java
 * Work_History_Bill_Of_Materials
 * Work_History_File_Inventory
 * File_Discovery_Pattern_Matches_Pending_Identification
 * Code_Matches_Pending_Identification_Precision
 * Code_Matches_Precision
 * Code_Matches_All
 * License_Texts
 * Code_Label
 * Compare_Code_Matches_Precision
 * Compare_Code_Matches_All, Identification_Audit_Trail
 * File_Discovery_Patterns
 * Rapid_ID_Configurations
 * Analysis_Warnings_And_Errors
 * Link_To_External_Documents

As each sheet is populated, each column in the sheet will be populated with the data value(s) that correspond to the corresponding Protex data label. Valid data labels (template column headers) can be found in a report generated via the Protex web interface (from My Protex: select a project, click Report, select the relevant report sections, and click "Show Report"). In the Protex report: In some sections (e.g. Summary, Analysis Summary) the data label appears to the left of the data value; in other sections (e.g. Bill Of Materials) the data label is the column label. Be sure to include the trailing ":" or " -" when they appear in the data label.

## FileSystemConnector

* **connector.x.repositoryURL**: File path of the existing source code on disk.

## CVSConnector

* **connector.x.server**: hostname of the CVS server  
* **connector.x.port**: port number of the CVS server, default is 2401 
* **connector.x.user**: user account to authenticate against the CVS server 
* **connector.x.password**: CVS user password. See the Password Encryption section above.
* **connector.x.repositoryURL**: URL location of the CVS repository 
* **connector.x.module**: name of the module to checkout from the repository

## FTPConnector

* **connector.x.server**: hostname of the FTP server
* **connector.x.path**: path of the folder to download on the FTP server
* **connector.x.user**: user account to authenticate against the FTP server
* **connector.x.password**: FTP user password. See the Password Encryption section above.

## GITConnector

Requirement: git command line client.

* **connector.x.repositoryURL**: URL location of the GIT repository e.g "git://github.com/schacon/grit.git", exactly as you would include in a git command from the command line, unless prefer to specify the username/password (if required) via properties rather than in the URL (so that the password may be encrypted in the file. To specify the username and/or password via properties, see connector.x.user and connector.x.password below.

The Git connector supports:

Protocols:

* ssh protocol with public/private keys and optional username. Example: git clone ssh://myusername@mygitserver.mydomain.com/usr/src/git/MyRepo.git
* http and https protocols with optional username or username and password.
* git protocol.

SCM Operations:

* clone (root dir does not already contain the repo) or pull (root dir does already contain the repo).
* optional checkout (after clone or pull) of branch, commit, or tag.
 
 Optional properties: 

* **connector.x.user**: Git user account. Does not need to be supplied if it is not required or is included in the repositoryURL string. If supplied, it will be inserted into the URL automatically. For example: if user is set to "myusername" and the URL does not already contain an "@" character: ```https://github.com/testrepo/test``` becomes ```https://myusername@github.com/testrepo/test```.
* **connector.x.password**: Git user password. See the Password Encryption section above. Not required if the corresponding git clone command (from the command line) does not require a password (such as, for example, when SSH authentication using a public/private key pair is being used), or if the username and/or password is included in the value of connector.x.repositoryURL. If supplied, it will be inserted into the URL with the username automatically. For example: if user is set to "myusername" and password is set to "mypassword" and the URL does not already contain an "@" character: ```https://github.com/testrepo/test``` becomes ```https://myusername:mypassword@github.com/testrepo/test```.

* **connector.x.branch**: the branch to checkout.
* **connector.x.sha**: the commit (specified by SHA-1 value) to checkout. 
* **connector.x.tag**: the tag to checkout.

(Specify none or one of the branch, sha, and tag properties. If you specify none of them, the master branch will be checked out by default.)

## SubversionConnector

Requirement: svn command line client 1.7.1 or higher installed. 

**connector.x.repositoryURL**: URL location of the SVN repository e.g " http://mamba-vm/repos/AlphaFS-1.0Beta-Src/ "

Optional Parameters:  

* **connector.x.user**: user account to authenticate against the SVN server
* **connector.x.password**: SVN user password. See the **Password Encryption** section above.
* **connector.x.flags**: comma separated list of flags to add the svn command

## PerforceConnector

Requirement: p4 command line client installed and that a client session exists.

* **connector.x.port**: representation of the scm-win:1666 
* **connector.x.client**: name of the client session to use for the checkout 
* **connector.x.user**: user account to authenticate against the Perforce server
* **connector.x.password**: Perforce user password. See the Password Encryption section above.

Optional Parameters:  

* **connector.x.charset**: Character set used for translation of unicode files 
* **connector.x.executable**: path of the p4 executable
* **connector.x.fingerprint**: Fingerprint of the SSL server.

Example

* **connector.0.port**=scm-win:1666
* **connector.0.client**=myWorkspace
* **connector.0.user**=blackduck
* **connector.0.password**=blackduck
* **connector.0.new_project_name**=MyProtexProject

## MercurialConnector

Requirement: hg command line client installed. 

* **connector.repositoryURL**: full path of the Mercurial repository e.g "   http://mamba-vm:8000/usr/src/hg/repos/SampleFiles   "

Optional Parameters:

* **connector.x.user**: user account to authenticate against the Mercurial server
* **connector.x.password**: Mercurial user password. See the Password Encryption section above.

Note:  Mercurial, like GIT generally uses SSH for authentication.  If you wish to use http authentication, provide the username/password via properties instead of putting them into the URL.

## TeamFoundationConnector

Requirement: Team Foundation Explorer Everywhere cross-platform, command-line client installed and registered.

* **connector.x.server**: URL of the TFS server e.g http://scm-win:8800/tfs. This value should not include the collection name (the utility appends the collection name to this value).
* **connector.x.collection**: name of the collection where the project is stored, e.g DefaultCollection
* **connector.x.view**: name of the project surrounded in forward slashes. For example: connector.0.view=/Your Project/
* **connector.x.workspace**: name of the workspace for the checkout on the local machine, which may or may not exist already. The utility will create it if it does not exist.
* **connector.x.executable**: full path of the tf command executable e.g C:\\TEE-CLC-10.0.0\\tf.cmd

## NOPConnector

The NOPConnector does not fetch source from any SCM. Instead, it scans source that already exists in the connector.x.root folder.