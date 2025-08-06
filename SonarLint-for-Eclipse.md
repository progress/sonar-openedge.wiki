According to the [web page](http://www.sonarlint.org/eclipse/index.html):
> SonarLint is an Eclipse plugin that provides on-the-fly feedback to developers on new bugs and quality issues injected into Java, JavaScript and PHP code.

OpenEdge code can't be checked in SonarLint for Eclipse without a SonarQube server. Please refer to the [[Getting started]] page in order to set up a SonarQube server.

## Download and install

In order to install (or upgrade) SonarLint with Progress Developer Studio, please download the right version:
* For Developer Studio 11.7: [Version 6.2.2258](https://github.com/Riverside-Software/sonar-openedge/releases/download/V2.27.1/org.sonarlint.eclipse.site-6.2.2258.zip)
* For Developer Studio 12.2: [Version 11.10.5104](https://github.com/Riverside-Software/sonar-openedge/releases/download/V3.3.0/org.sonarlint.eclipse.site-11.10.5104-unsigned.zip)
* For Developer Studio 12.8: [Version 11.10.5104](https://github.com/Riverside-Software/sonar-openedge/releases/download/V3.3.0/org.sonarlint.eclipse.site-11.10.5104.zip)

🚯 Please don't report issues to the public mailing lists of SonarLint, as this is not a supported configuration.

⚠️ Plugin can only be executed on PDS 11.7, 12.2 and 12.8. CABL version 2.17 (or more recent) is required.

From Progress Developer Studio:
* choose `Help` -> `Install new software...`
* click on `Add...`, then on the `Archive...` button and select the ZIP file you just downloaded
* check the two boxes `SonarLint for Eclipse` and `Required dependencies`
* click on `Next >` and follow the instructions
* restart Progress Developer Studio

## Server configuration

Open the `SonarLint Bindings` view, then configure your server connection:

[[img/sle-server.gif]]
[:link: Open image](https://github.com/Riverside-Software/sonar-openedge/wiki/img/sle-server.gif)

## Project configuration

Make sure your project is available on SonarQube (analyzed at least once). Right-click on your project, and select `SonarLint` -> `Bind to SonarQube or SonarCloud`, then attach your OpenEdge project to a SonarQube project using the SonarQube project key.

[[img/sle-attach.gif]]
[:link: Open image](https://github.com/Riverside-Software/sonar-openedge/wiki/img/sle-attach.gif)

## FAQ and tips

### Source code can't be parsed because of missing &lt;table&gt;

* First verify that all databases have a unique identifier. This can be found by executing `FIND FIRST _db.
MESSAGE _db-guid.` while connected to each database. Any duplicates in the list of GUIDs will probably lead to an inconsistent database schema in SonarLint.
* If using TCP/IP database connections, the schema may not be available immediately from Developer Studio. You can use `OpenEdge -> Refresh cache` in Developer Studio to refresh the schema.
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

## SonarLint on PDSOE 12.8

The SonarLint Rule Description view shows erratic behavior when displaying description (missing sections among other things). PDSOE defines Edge as the default browser in Eclipse, which has known limitations when it's embedded as a view. Edge is only used to display the Progress welcome page. Reverting to the default browser will solve the problem. This can be done by commenting line 31 in `%DLC%\oeide\launchPDSOE.bat`:
```
REM If edge is found in the machine and is of not server we will set default browser as edge
IF %foundEdge% == true (
   echo "Microsoft Edge browser exists.Configuring default as Microsoft Edge"
   find "-Dorg.eclipse.swt.browser.DefaultType" %DLC%/oeide/eclipse/eclipse.ini >NUL
   REM Add REM at the beginning of next line
   if errorlevel  1 ECHO -Dorg.eclipse.swt.browser.DefaultType="edge">>%DLC%/oeide/eclipse/eclipse.ini
)
```


## SonarLint on PDSOE 12.7

Starting from PDSOE 12.7, the SonarLint Rule Description view can't be displayed, and throws an exception in the SonarLint Console:
```
Unable to open external browser
java.net.MalformedURLException: unknown protocol: data
	at java.base/java.net.URL.<init>(URL.java:681)
	at java.base/java.net.URL.<init>(URL.java:569)
	at java.base/java.net.URL.<init>(URL.java:516)
    ...
```
PDSOE defines Edge as the default browser in Eclipse, which has known limitations when it's embedded as a view. Edge is only used to display the Progress welcome page. Reverting to the default browser will solve the problem. This can be done by removing the following line in `%DLC%\oeide\eclipse\eclipse.ini`:
```
-Dorg.eclipse.swt.browser.DefaultType="edge"
```

## SonarLint on PDSOE 11.7 and connected to SonarQube 9.x

As PDSOE 11.7 is based on Eclipse 4.5 (released in 2015) and Java 8, there is an incompatibility between SonarLint and Eclipse secure storage. If you have an error message when trying to connect to the remote SonarQube server, then you should delete the existing secure storage:
 * Open Eclipse preferences
 * Section General > Security > Secure Storage, then Contents tab
 * Select existing "Default Secure Storage" and click on Delete

## SonarLint on PDSOE 11.7 and connected to SonarQube 10.x

While not recommended, you can use the latest version of SonarLint (6.2.2244) to connect to SonarQube 10.x from PDSOE 11.7. This has been tested up to 10.3 ; ugly workarounds had to be found to keep PDSOE compatible with SonarLint, and higher version of SonarQube will probably break additional things. 

