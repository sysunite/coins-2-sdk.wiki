The source code is structured by pom.xml files. These provide the Maven project structure. The following profiles can be activated for extra build functionality:

### generate dlls
(ikvm needed)

Create a dll version of the coins-api.jar and an exe version of the coins-cli.jar. These are placed in the dist-folder.

### generate libraries with dlls
(ikvm needed, and a local install of coins-cli)

Create a cbim.jar and a qudt.jar from the rdf sources. Also create dll versions of it.

### generate libraries without dlls
(a local install of coins-cli needed)

Create a cbim.jar and a qudt.jar from the rdf sources.

### generate library jars for testsuite
(a local install of coins-cli needed)

Create jar-files from rdf sources that are needed for the testsuite.
