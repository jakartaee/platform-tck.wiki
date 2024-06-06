This page contains notes on the legacy CTS framework.

## Notes on the build.xml tasks

### package
The package target is required in all build.xml files, but it may be imported. Typically this is either invoking ts.vehicles or it is calling 
other tasks like ts.ejbjar, ts.clientjar, ts.ear, ts.war, to build the test artifact(s).

### ts.vehicles 
The ts.vehicles macrodef defined in ts.home/bin/xml/ts.vehicles.xml defines how to build the vehicle test artifacts. It loops through all vehicles defined for a given test package and creates the artifacts.


