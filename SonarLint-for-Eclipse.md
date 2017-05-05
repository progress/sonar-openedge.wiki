According to the [web page](http://www.sonarlint.org/eclipse/index.html):
> SonarLint is an Eclipse plugin that provides on-the-fly feedback to developers on new bugs and quality issues injected into Java, JavaScript and PHP code.

OpenEdge code can't be checked in SonarLint for Eclipse without a SonarQube server. Please refer to the [[Getting started]] page in order to setup a SonarQube server.

## Download

In order to check OpenEdge code, please download a modified version of SonarLint Eclipse [here](https://ci.rssw.eu/job/sonarlint-eclipse/job/OEWhiteList2).

🚯 Please don't report issues to the public mailing lists of SonarLint, as this is not a supported configuration.

⚠️ Plugin can only be executed on PDS 11.6 and 11.7 ; however, as JDK8 is also a requirement, the JVM executable for 11.6 has to point to a JDK/JRE 8. PDS 11.7 uses JDK8 by default.

Your SonarQube instance must run version 1.9.9 of the OpenEdge plugin, and version 1.0.12 of the rules.

## Installation

From Progress Developer Studio:
* choose 'Help' -> 'Install new software...'
* click on 'Add...', then on the 'Archive...' button and select the ZIP file you just downloaded
* check the two boxes 'SonarLint for Eclipse' and 'Optional Configuration Helpers'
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

## In trouble?

In case you don't see any issue reported in your source code, then you should enable 'Analysis log' and 'Verbose output' in the SonarLint Console (from Console view).

[[img/sl-console1.png]]

[[img/sl-console2.png]]

## Current status

What is currently available is considered pre-alpha, but we're sure a lot of people will ❤️ it ! Feel free to submit your comments, issues, requests