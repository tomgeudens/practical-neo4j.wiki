**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose … **it does** !

**Version**: this document is current for version **3.5.20**

**Last Update**: 2020/07/23 - APOC update

**Important**: All of the below is executed in a commandline window (cmd)  !

## One - Location Location Location

This document will assume everything (software, installation, database) is going to happen in a single **neo4j** folder (which is created below). This folder must reside in a location that is writable for the user with which you are logged on. No elevated rights will be needed (and try to avoid using an Administrator user). The **C:\users\<your user>\Documents** folder is perfect.

```
C:\Users\<youruser>\Documents>mkdir neo4j
C:\Users\<youruser>\Documents>mkdir neo4j\scripts
C:\Users\<youruser>\Documents>cd neo4j
C:\Users\<youruser>\Documents\neo4j>
```

Now, six scripts need to be put in the scripts folder. You can download these from here :
* [version.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/version.ps1)
* [download.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/download.ps1)
* [unpack.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/unpack.ps1)
* [settings.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/settings.ps1)
* [start.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/start.ps1)
* [environment.bat](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/environment.bat)

If you are unable to download them, the content can be found in the Appendix. Please create them yourself and put them in the above created scripts folder.

```
C:\Users\<youruser>\Documents\neo4j>dir scripts
Directory of C:\Users\<youruser>\Documents\neo4j\scripts
... 2.042 download.ps1
...   216 environment.bat
... 1.337 settings.ps1
...   599 start.ps1
... 1.954 unpack.ps1
...   190 version.ps1
6 File(s)   6.338 bytes
```

**Yes** it is possible to do things completely manual, however :
* This is quite error-prone and may eat up a great deal of time in a training or experiment
* If you can not run the scripts (because of limitations on your laptop) it’s unlikely that you’ll be able to run Neo4j anyway … (the Desktop installation will very likely also fail to start a database).

So with the scripts in place we are ready for the next step …

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/zulu8.48.0.51-ca-jre8.0.262-win_x64.zip](https://cdn.azul.com/zulu/bin/zulu8.48.0.51-ca-jre8.0.262-win_x64.zip)
Neo4j Enterprise Server | [install/neo4j-enterprise-3.5.20-windows.zip](https://neo4j.com/artifact.php?name=neo4j-enterprise-3.5.20-windows.zip)
APOC library | [install/apoc-3.5.0.13-all.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/3.5.0.13/apoc-3.5.0.13-all.jar)
APOC MongoDB dependencies | [install/apoc-mongodb-dependencies-3.5.0.13.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/3.5.0.13/apoc-mongodb-dependencies-3.5.0.13.jar)
GDS library | [install/neo4j-graph-data-science-1.1.3-standalone.zip](https://s3-eu-west-1.amazonaws.com/com.neo4j.graphalgorithms.dist/graph-data-science/neo4j-graph-data-science-1.1.3-standalone.zip)

The instructions below will use a simple script (using powershell commands) to accomplish this. In the **Appendix** to this document you will find the content of the script.

```
C:\Users\<youruser>\Documents\neo4j>powershell -ExecutionPolicy Bypass -File scripts\download.ps1
Downloading - there is no progress indicator! Please be patient!
Creating 'install' folder
Setting the versions ...
Versions set
Neo4j to:  C:\Users\<youruser>\Documents\neo4j\install\neo4j-enterprise-3.5.20-windows.zip
JRE to:  C:\Users\<youruser>\Documents\neo4j\install\zulu8.48.0.51-ca-jre8.0.262-win_x64.zip
APOC to:  C:\Users\<youruser>\Documents\neo4j\install\apoc-3.5.0.13-all.jar
APOC MongoDB Dependencies to:  C:\Users\<youruser>\Documents\neo4j\install\apoc-mongodb-dependencies-3.5.0.13.jar
GDS to:  C:\Users\<youruser>\Documents\neo4j\install\neo4j-graph-data-science-1.1.3-standalone.zip
All Done!
```

Again, yes that means that you need to be able to execute powershell scripts/commands. That’s a prerequisite anyway, no way around it.
Next up … unpacking the softwares …

## Three - Unpacking the softwares

In this step both the java and and the neo4j softwares are unpacked and the apoc jar file is put in the correct location. As in the previous step a small script (content in the **Appendix**) will be used to do that.

```
C:\Users\<youruser>\Documents\neo4j>powershell -ExecutionPolicy Bypass -File scripts\unpack.ps1
Unpacking the downloads...
Setting the versions ...
Versions set
That's Neo4j done
JRE as well
GDS too
APOC is now in place
APOC MongoDB dependencies are now in place
GDS is now in place
All Done!

C:\Users\<youruser>\Documents\neo4j>dir
…  <DIR>  .
…  <DIR>  ..
…  <DIR>  install
…  <DIR>  neo4j-enterprise-3.5.20
…  <DIR>  scripts
…  <DIR>  zulu8.48.0.51-ca-jre8.0.262-win_x64

C:\Users\<youruser>\Documents\neo4j>dir neo4j-enterprise-3.5.20\plugins
... 15.950.564 apoc-3.5.0.13-all.jar
...  1.483.697 apoc-mongodb-dependencies-3.5.0.13.jar
...  5.011.219 neo4j-graph-data-science-1.1.3-standalone.jar
...      2.256 README.txt
```
With that done, it’s time for some basic customization …
