**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **4.1.1**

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
* [version.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/version.ps1)
* [download.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/download.ps1)
* [unpack.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/unpack.ps1)
* [settings.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/settings.ps1)
* [start.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/start.ps1)
* [environment.bat](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/environment.bat)

```
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/version.ps1', 'scripts\version.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/download.ps1', 'scripts\download.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/unpack.ps1', 'scripts\unpack.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/settings.ps1', 'scripts\settings.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/start.ps1', 'scripts\start.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/environment.bat', 'scripts\environment.bat') }"
```
Do verify the sizes match up ...

```
C:\Users\<youruser>\Documents\neo4j>dir scripts
...       2.449 download.ps1
...         212 environment.bat
...       1.674 settings.ps1
...         599 start.ps1
...       2.343 unpack.ps1
...         186 version.ps1

6 File(s) 7.463 bytes
```

**Yes** it is possible to do things completely manual, however :
* This is quite error-prone and may eat up a great deal of time in a training or experiment
* If you can not run the scripts (because of limitations on your laptop) it’s unlikely that you’ll be able to run Neo4j anyway ... (the Desktop installation will very likely also fail to start a database).

So with the scripts in place we are ready for the next step ...

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/zulu11.41.23-ca-jre11.0.8-win_x64.zip](https://cdn.azul.com/zulu/bin/zulu11.41.23-ca-jre11.0.8-win_x64.zip)
Neo4j Enterprise Server | [install/neo4j-enterprise-4.1.1-windows.zip](https://neo4j.com/artifact.php?name=neo4j-enterprise-4.1.1-windows.zip)
APOC library | [install/apoc-4.1.0.1-all.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.1.0.1/apoc-4.1.0.1-all.jar)
APOC NLP dependencies | [install/apoc-nlp-dependencies-4.1.0.1.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.1.0.1/apoc-nlp-dependencies-4.1.0.1.jar)
APOC MongoDB dependencies | [install/apoc-mongodb-dependencies-4.1.0.1.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.1.0.1/apoc-mongodb-dependencies-4.1.0.1.jar)
GDS library | [install/neo4j-graph-data-science-1.3.0-standalone.zip](https://s3-eu-west-1.amazonaws.com/com.neo4j.graphalgorithms.dist/graph-data-science/neo4j-graph-data-science-1.3.0-standalone.zip)

The instructions below will use a simple script (using powershell commands) to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
C:\Users\<youruser>\Documents\neo4j>powershell -ExecutionPolicy Bypass -File scripts\download.ps1
Downloading - there is no progress indicator! Please be patient!
Creating 'install' folder
Setting the versions ...
Versions set
Neo4j to:  C:\Users\<youruser>\Documents\neo4j\install\neo4j-enterprise-4.1.1-windows.zip
JRE to:  C:\Users\<youruser>\Documents\neo4j\install\zulu11.41.23-ca-jre11.0.8-win_x64.zip
APOC to:  C:\Users\<youruser>\Documents\neo4j\install\apoc-4.1.0.1-all.jar
APOC NLP Dependencies to:  C:\Users\<youruser>\Documents\neo4j\install\apoc-nlp-dependencies-4.1.0.1.jar
APOC MongoDB Dependencies to:  C:\Users\<youruser>\Documents\neo4j\install\apoc-mongodb-dependencies-4.1.0.1.jar
GDS to:  C:\Users\<youruser>\Documents\neo4j\install\neo4j-graph-data-science-1.3.0-standalone.zip
All Done!
```

Again, yes that means that you need to be able to execute powershell scripts/commands. That’s a prerequisite anyway, no way around it.
Next up ... unpacking the softwares ...

## Three - Unpacking the softwares

In this step both the java and and the neo4j softwares are unpacked and the apoc jar file is put in the correct location. As in the previous step a small script (that you downloaded earlier) will be used to do that.

```
C:\Users\<youruser>\Documents\neo4j>powershell -ExecutionPolicy Bypass -File scripts\unpack.ps1
Unpacking the downloads...
Setting the versions ...
Versions set
That's Neo4j done
JRE as well
GDS too
APOC is now in place
APOC NLP dependencies are now in place
APOC MongoDB dependencies are now in place
GDS is now in place
All Done!

C:\Users\<youruser>\Documents\neo4j>dir
...  <DIR>  install
...  <DIR>  neo4j-enterprise-4.1.1
...  <DIR>  scripts
...  <DIR>  zulu11.41.23-ca-jre11.0.8-win_x64

C:\Users\<youruser>\Documents\neo4j>dir neo4j-enterprise-4.1.1\plugins
...  18.506.139 apoc-4.1.0.1-all.jar
...   1.483.695 apoc-mongodb-dependencies-4.1.0.1.jar
...  10.848.418 apoc-nlp-dependencies-4.1.0.1.jar
...   7.343.836 neo4j-graph-data-science-1.3.0-standalone.jar
...       2.266 README.txt
```
With that done, it’s time for some basic customization ...
