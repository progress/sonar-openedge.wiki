According to the [web page](http://www.sonarlint.org/eclipse/index.html):
> SonarLint is an Eclipse plugin that provides on-the-fly feedback to developers on new bugs and quality issues injected into Java, JavaScript and PHP code.

OpenEdge code can't be checked in SonarLint for Eclipse without a SonarQube server. Please refer to the [[Getting started]] page in order to setup a SonarQube server.

## Download

In order to check OpenEdge code, please download a modified version [here](https://ci.rssw.eu/job/sonarlint-eclipse/job/OEWhiteList).

🚯 Please don't report issues to the public mailing lists of SonarLint, as this is not a supported configuration.

## Installation

From Progress Developer Studio:
* choose 'Help' -> 'Install new software...'
* click on 'Add...', then on the 'Archive...' button and select the ZIP file you just downloaded
* check the two boxes 'SonarLint for Eclipse' and 'Optional Configuration Helpers'
* click on 'Next >' and follow the instructions
* restart Progress Developer Studio

[[img/sle-install.gif]]

## Server configuration

Open the 'SonarQube Servers' view, then configure your server connection

[[img/sle-server.gif]]

## Project configuration

Right-click on your project, and select 'SonarLint' -> 'Bind to a SonarQube project', then attach your OpenEdge project to a SonarQube project using the SonarQube project key.
Once attached, right-click on the project, and select 'Properties', then SonarLint > Analyzer properties.
You'll have to create at least `sonar.sources` and `sonar.oe.propath` properties. 

[[img/sle-attach.gif]]

## Current status

What is currently available is considered pre-alpha, but we're sure a lot of people will ❤️ it ! Feel free to submit your comments, issues, requests