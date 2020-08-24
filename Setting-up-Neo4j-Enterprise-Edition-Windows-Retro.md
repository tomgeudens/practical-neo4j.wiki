**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **3.5.21**

**Last Update**: 2020/08/24 - Update to Neo4j Server 3.5.21 and Zulu Java patch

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

```
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/version.ps1', 'scripts\version.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/download.ps1', 'scripts\download.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/unpack.ps1', 'scripts\unpack.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/settings.ps1', 'scripts\settings.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/start.ps1', 'scripts\start.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/environment.bat', 'scripts\environment.bat') }"
```
Do verify the sizes match up ...
```
C:\Users\<youruser>\Documents\neo4j>dir scripts
Directory of C:\Users\<youruser>\Documents\neo4j\scripts
... 3.825 download.ps1
...   216 environment.bat
... 1.825 settings.ps1
...   599 start.ps1
... 3.401 unpack.ps1
...   190 version.ps1
6 File(s)   10.100 bytes
```

**Yes** it is possible to do things completely manual, however :
* This is quite error-prone and may eat up a great deal of time in a training or experiment
* If you can not run the scripts (because of limitations on your laptop) it’s unlikely that you’ll be able to run Neo4j anyway ... (the Desktop installation will very likely also fail to start a database).

So with the scripts in place we are ready for the next step ...

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/zulu8.48.0.53-ca-jre8.0.265-win_x64.zip](https://cdn.azul.com/zulu/bin/zulu8.48.0.53-ca-jre8.0.265-win_x64.zip)
Neo4j Enterprise Server | [install/neo4j-enterprise-3.5.21-windows.zip](https://neo4j.com/artifact.php?name=neo4j-enterprise-3.5.21-windows.zip)
APOC library | [install/apoc-3.5.0.14-all.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/3.5.0.14/apoc-3.5.0.14-all.jar)
APOC MongoDB dependencies | [install/apoc-mongodb-dependencies-3.5.0.14.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/3.5.0.14/apoc-mongodb-dependencies-3.5.0.14.jar)
GDS library | [install/neo4j-graph-data-science-1.1.4-standalone.zip](https://s3-eu-west-1.amazonaws.com/com.neo4j.graphalgorithms.dist/graph-data-science/neo4j-graph-data-science-1.1.4-standalone.zip)

The instructions below will use a simple script (using powershell commands) to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
C:\Users\<youruser>\Documents\neo4j>powershell -ExecutionPolicy Bypass -File scripts\download.ps1
Downloading - there is no progress indicator! Please be patient!
Creating 'install' folder ... Done!
Setting the versions ... Done!
Neo4j to:  C:\Users\Tom Geudens\Documents\neo4j\install\neo4j-enterprise-3.5.21-windows.zip  ... Done!
JRE to:  C:\Users\Tom Geudens\Documents\neo4j\install\zulu8.48.0.53-ca-jre8.0.265-win_x64.zip  ... Done!
APOC to:  C:\Users\Tom Geudens\Documents\neo4j\install\apoc-3.5.0.14-all.jar  ... Done!
APOC MongoDB Dependencies to:  C:\Users\Tom Geudens\Documents\neo4j\install\apoc-mongodb-dependencies-3.5.0.14.jar  ... Done!
GDS to:  C:\Users\Tom Geudens\Documents\neo4j\install\neo4j-graph-data-science-1.1.4-standalone.zip  ... Done!

Downloading Complete
```

Again, yes that means that you need to be able to execute powershell scripts/commands. That is a prerequisite anyway, no way around it. 

Do check that the sizes match with yours !
```
C:\Users\<youruser>\Documents\neo4j>dir install
...  15.950.562 apoc-3.5.0.14-all.jar
...   1.483.697 apoc-mongodb-dependencies-3.5.0.14.jar
... 170.720.325 neo4j-enterprise-3.5.21-windows.zip
...   4.535.739 neo4j-graph-data-science-1.1.4-standalone.zip
...  40.183.305 zulu8.48.0.53-ca-jre8.0.265-win_x64.zip
```

Next up ... unpacking the softwares ...

## Three - Unpacking the softwares

In this step both the java and and the neo4j softwares are unpacked and the apoc jar file is put in the correct location. As in the previous step a small script (that you downloaded earlier) will be used to do that.

```
C:\Users\<youruser>\Documents\neo4j>powershell -ExecutionPolicy Bypass -File scripts\unpack.ps1
Unpacking the downloads...
Setting the versions ... Done!
Unpacking Neo4j ... Done!
Unpacking JRE ... Done!
Unpacking GDS ... Done!
Moving APOC ... Done!
Moving APOC MongoDB Dependencies ... Done!
Moving GDS ... Done!

Unpacking Complete

C:\Users\<youruser>\Documents\neo4j>dir
...  <DIR>  .
...  <DIR>  ..
...  <DIR>  install
...  <DIR>  neo4j-enterprise-3.5.21
...  <DIR>  scripts
...  <DIR>  zulu8.48.0.53-ca-jre8.0.265-win_x64

C:\Users\<youruser>\Documents\neo4j>dir neo4j-enterprise-3.5.21\plugins
... 15.950.562 apoc-3.5.0.14-all.jar
...  1.483.697 apoc-mongodb-dependencies-3.5.0.14.jar
...  5.010.032 neo4j-graph-data-science-1.1.4-standalone.jar
...      2.256 README.txt
```
With that done, it’s time for some basic customization ...

## Four - Settings

Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below (that you downloaded earlier) fixes what needs fixing and also sets the initial password for the database to **trinity**. Alternatively you can also modify the **neo4j.conf** file manually, the statement shows all the changes you need to make.

```
C:\Users\<youruser>\Documents\neo4j>powershell -ExecutionPolicy Bypass -File scripts\settings.ps1
Changing Settings...
Setting the versions ... Done!
Adding config to  C:\Users\<youruser>\Documents\neo4j\neo4j-enterprise-3.5.21\conf\neo4j.conf
         * metrics.enabled=false
         * dbms.security.procedures.unrestricted=apoc.*,gds.*
         * dbms.connectors.default_listen_address=0.0.0.0
         * dbms.memory.heap.initial_size=1024m
         * dbms.memory.heap.max_size=1024m
         * dbms.memory.pagecache.size=1g
         * dbms.udc.enabled=false
         * dbms.tx_log.rotation.retention_policy=1G size
         * apoc.export.file.enabled=true
         * apoc.import.file.enabled=true
Done!
Setting JAVA_HOME Environment Variable for this session ... Done!
Importing Neo4j Modules ... Done!
Setting neo4j initial password ... Changed password for user 'neo4j'.
0
Done!

Settings Complete
```
Ready to start now ...

## Five - Starting

We are going to be running the database in **console** mode. That means that the command we are going to issue will continue running in the foreground (so do **not** close that terminal window unless you want to bring down the database). Normally speaking you don’t need a script for that. However, you do need to have the correct Java (**8** for Neo4j 3.5.x) set up, so while the alternative manual commands are shown below, there’s still a script (that you downloaded earlier) available to do it ...

```
C:\Users\<youruser>\Documents\neo4j>powershell -ExecutionPolicy Bypass -File scripts\start.ps1
Starting Neo4j!
Setting the versions ... Done!
2020-08-24 09:45:00.170+0000 INFO  ======== Neo4j 3.5.21 ========
2020-08-24 09:45:00.175+0000 INFO  Starting...
2020-08-24 09:45:01.098+0000 INFO  Initiating metrics...
2020-08-24 09:45:01.100+0000 WARN  Exporting tool have been configured to report values to but no metrics were enabled. Disabling kernel metrics extension.
2020-08-24 09:45:07.551+0000 INFO  Bolt enabled on 0.0.0.0:7687.
2020-08-24 09:45:08.551+0000 INFO  Started.
2020-08-24 09:45:08.613+0000 INFO  Mounted REST API at: /db/manage
2020-08-24 09:45:09.143+0000 INFO  Remote interface available at http://localhost:7474/
```
**Enjoy!**

**Alternative - 1**
```
C:\Users\<youruser>\Documents\neo4j>set JAVA_HOME=%CD%\zulu8.48.0.53-ca-jre8.0.265-win_x64
C:\Users\<youruser>\Documents\neo4j>set PATH=%JAVA_HOME%\bin;%PATH%
C:\Users\<youruser>\Documents\neo4j>neo4j-enterprise-3.5.21\bin\neo4j.bat console
2020-08-24 09:45:00.170+0000 INFO  ======== Neo4j 3.5.21 ========
2020-08-24 09:45:00.175+0000 INFO  Starting...
...
```

**Alternative - 2**
``` 
C:\Users\<youruser>\Documents\neo4j>scripts\environment.bat
C:\Users\<youruser>\Documents\neo4j>neo4j-enterprise-3.5.21\bin\neo4j.bat console
2020-08-24 09:45:00.170+0000 INFO  ======== Neo4j 3.5.21 ========
2020-08-24 09:45:00.175+0000 INFO  Starting...
...
```

## Appendix - Just the commands

The observation has been made that it can be hard to correctly cut-and-paste the commands from in between the output and the explanation. Below you'll therefore find just the necessary commands.

**Setup**

The assumption is made that you are in a cmd window and have positioned yourself in the location where the self-contained setup needs to go
```
mkdir neo4j
mkdir neo4j\scripts
cd neo4j
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/version.ps1', 'scripts\version.ps1') }"
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/download.ps1', 'scripts\download.ps1') }"
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/unpack.ps1', 'scripts\unpack.ps1') }"
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/settings.ps1', 'scripts\settings.ps1') }"
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/start.ps1', 'scripts\start.ps1') }"
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/environment.bat', 'scripts\environment.bat') }"
```

**Installation**

The assumption is made that you are in a cmd window and have positioned yourself inside the **neo4j** folder (created in **Setup**).
```
powershell -ExecutionPolicy Bypass -File scripts\download.ps1
powershell -ExecutionPolicy Bypass -File scripts\unpack.ps1
powershell -ExecutionPolicy Bypass -File scripts\settings.ps1
```

**Alternative Setup + Installation**

On doing the review of the scripts, **Chris Skardon** also provided a script that does the whole setup and installation in one go.
```
mkdir neo4j
mkdir neo4j\scripts
cd neo4j
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/threefive/windows/DoAllUpToStart.ps1', 'scripts\DoAllUpToStart.ps1') }"
powershell -ExecutionPolicy Bypass -File scripts\DoAllUpToStart.ps1 -password trinity
```

**Running**

Whereas **Setup** and **Installation** are only executed once, this one is repeated every time you want to start the database. The assumption is made that you are in a cmd window and have positioned yourself inside the **neo4j** folder (created in **Setup**).
```
powershell -ExecutionPolicy Bypass -File scripts\start.ps1
```
