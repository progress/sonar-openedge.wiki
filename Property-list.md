# Work in progress - Do not use

The OpenEdge plugin for SonarQube can be configured through the following properties (on top of the [standard SonarQube properties](http://docs.sonarqube.org/display/SONAR/Analysis+Parameters)):

### General

* `sonar.oe.file.suffixes`: control file extensions analyzed by the SonarQube scanner (default value: `p,w,i,cls`)
* `sonar.oe.binaries`

### AST and rules

* `sonar.oe.proparse.debug`: generate HTML description of abstract syntax tree of each OpenEdge procedure. Files are generated in `.proparse` directory
* `sonar.oe.skipProparse`: skip abstract syntax tree generation and rules execution on OpenEdge procedures and classes

### Copy-paste detector

* `sonar.oe.cpd.annotations`: comma-separated list of annotations telling the CPD engine to code blocks. Example : `@Progress.Lang.Generated,@Generated`
* `sonar.oe.cpd.skip_methods`: comma-separated list of method names telling the CPD engine to entirely skip a method
* `sonar.oe.cpd.skip_procedures`: comma-separated list of procedure and function names telling the CPD engine to entirely skip a procedure or function
* `sonar.oe.cpd.debug`: generate a debug file for the copy-paste detector. Files are generated in `.cpd` directory

### XREF

* `sonar.oe.xref.filter`