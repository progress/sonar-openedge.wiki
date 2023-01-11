According to the [web page](http://www.sonarlint.org/eclipse/index.html):
> SonarLint is an Eclipse plugin that provides on-the-fly feedback to developers on new bugs and quality issues injected into Java, JavaScript and PHP code.

OpenEdge code can't be checked in SonarLint for Eclipse without a SonarQube server. Please refer to the [[Getting started]] page in order to set up a SonarQube server.

## Download and install

In order to install (or upgrade) SonarLint with Progress Developer Studio, please download the right version:
* For Developer Studio 11.7: [Version 6.2.2208](https://github.com/Riverside-Software/sonar-openedge/releases/download/V2.16.0/org.sonarlint.eclipse.site-6.2.2208.zip)
* For Developer Studio 12.2 and newer: [Version 7.6.2302](https://github.com/Riverside-Software/sonar-openedge/releases/download/V2.19.1/org.sonarlint.eclipse.site-7.6.2302.zip)

🚯 Please don't report issues to the public mailing lists of SonarLint, as this is not a supported configuration.

⚠️ Plugin can only be executed on PDS 11.7 and 12.x. Your SonarQube instance must run version 2.8.0 (or greater) of the OpenEdge plugin and of the rules plugin. 

From Progress Developer Studio:
* choose 'Help' -> 'Install new software...'
* click on 'Add...', then on the 'Archive...' button and select the ZIP file you just downloaded
* check the two boxes 'SonarLint for Eclipse' and 'Required dependencies'
* click on 'Next >' and follow the instructions
* restart Progress Developer Studio

[[img/sle-install.gif]]
[:link: Open image](https://github.com/Riverside-Software/sonar-openedge/wiki/img/sle-install.gif)

## Server configuration

Open the 'SonarQube Servers' view, then configure your server connection

[[img/sle-server.gif]]
[:link: Open image](https://github.com/Riverside-Software/sonar-openedge/wiki/img/sle-server.gif)

## Project configuration

Right-click on your project, and select 'SonarLint' -> 'Bind to a SonarQube project', then attach your OpenEdge project to a SonarQube project using the SonarQube project key.
Once attached, right-click on the project, and select 'Properties', then SonarLint > Analyzer properties.
You'll have to create at least `sonar.sources` and `sonar.oe.propath` properties. 

[[img/sle-attach.gif]]
[:link: Open image](https://github.com/Riverside-Software/sonar-openedge/wiki/img/sle-attach.gif)

The properties list is available: [[Property-list]]

## FAQ and tips

### Source code can't be parsed because of missing &lt;table&gt;

* First verify that all databases have a unique identifier. This can be found by executing `FIND FIRST _db.
MESSAGE _db-guid.` while connected to each database. Any duplicates in the list of GUIDs will probably lead to an inconsistent database schema in SonarLint.
* Then if databases are connected in TCP/IP, the schema may not be available immediately from Developer Studio. You can use `OpenEdge -> Refresh cache` in Developer Studio to refresh the schema.
* You can also delete the `.schema` files in `<project_root>/.sonarlint` to force a refresh during the next analysis

### Unable to analyze XML XREF due to org.xml.sax.SAXParseException

If workspace option `Build automatically` (from `Project` menu) is unset, and `Compile on save if required` (from `Preferences -> Progress OpenEdge -> Editor -> Build`) is set, then SonarLint and the compiler are triggered at the same time, and then XML files can't be parsed correctly as they may not be fully generated. In this case, disable `Run SonarLint automatically` from SonarLint, and trigger analysis manually.

## In trouble?

In case you don't see any issue reported in your source code, then you should enable 'Analysis log' and 'Verbose output' in the SonarLint Console (from Console view).

[[img/sl-console1.png]]

[[img/sl-console2.png]]

## Annotations

SonarLint annotations can be configured in the Eclipse preferences, section General > Editors > Text editors > Annotations

[[img/annotations.png]]

## SonarLint on PDSOE 11.7 and connected to SonarQube 9.x

As PDSOE 11.7 is based on Eclipse 4.5 (released in 2015), there is a small incompatibility between SonarLint and Eclipse secure storage. If you have an error message when trying to connect to the remote SonarQube server, then you should delete the existing secure storage:
 * Open Eclipse preferences
 * Section General > Security > Secure Storage, then Contents tab
 * Select existing "Default Secure Storage" and click on Delete
