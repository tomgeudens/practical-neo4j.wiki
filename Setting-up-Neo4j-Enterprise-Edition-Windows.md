**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **4.1.3**

**Last Update**: 2020/10/30 - GDS update and Neo4j Server update

**Important**: All of the below is executed in a commandline window (cmd)  !

## One - Location Location Location

This document will assume everything (software, installation, database) is going to happen in a single **neo4j** folder (which is created below). This folder must reside in a location that is writable for the user with which you are logged on. No elevated rights will be needed (and try to avoid using an Administrator user). The **C:\users\<your user>\Documents** folder is perfect.

```
C:\Users\<youruser>\Documents>mkdir neo4j
C:\Users\<youruser>\Documents>mkdir neo4j\scripts
C:\Users\<youruser>\Documents>cd neo4j
C:\Users\<youruser>\Documents\neo4j>
```

Everything that follows will assume that you are positioned in the neo4j folder !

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
...       2.598 download.ps1
...         212 environment.bat
...       2.130 settings.ps1
...         599 start.ps1
...       3.395 unpack.ps1
...         215 version.ps1

6 File(s) 9.149 bytes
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
Neo4j Enterprise Server | [install/neo4j-enterprise-4.1.3-windows.zip](https://neo4j.com/artifact.php?name=neo4j-enterprise-4.1.3-windows.zip)
APOC library | [install/apoc-4.1.0.2-all.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.1.0.2/apoc-4.1.0.2-all.jar)
APOC NLP dependencies | [install/apoc-nlp-dependencies-4.1.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.1.0.2/apoc-nlp-dependencies-4.1.0.2.jar)
APOC MongoDB dependencies | [install/apoc-mongodb-dependencies-4.1.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.1.0.2/apoc-mongodb-dependencies-4.1.0.2.jar)
GDS library | [install/neo4j-graph-data-science-1.3.4-standalone.zip](https://s3-eu-west-1.amazonaws.com/com.neo4j.graphalgorithms.dist/graph-data-science/neo4j-graph-data-science-1.3.4-standalone.zip)

The instructions below will use a simple script (using powershell commands) to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
C:\Users\<youruser>\Documents\neo4j>powershell -ExecutionPolicy Bypass -File scripts\download.ps1
Downloading - there is no progress indicator! Please be patient!
Creating 'install' folder ... Done!
Setting the versions ... Done!
Neo4j to: C:\Users\<youruser>\Documents\neo4j\install\neo4j-enterprise-4.1.3-windows.zip  ... Done!
JRE to: C:\Users\<youruser>\Documents\neo4j\install\zulu11.41.23-ca-jre11.0.8-win_x64.zip  ... Done!
APOC to: C:\Users\<youruser>\Documents\neo4j\install\apoc-4.1.0.2-all.jar  ... Done!
APOC NLP Dependencies to: C:\Users\<youruser>\Documents\neo4j\install\apoc-nlp-dependencies-4.1.0.2.jar  ... Done!
APOC MongoDB Dependencies to: C:\Users\<youruser>\Documents\neo4j\install\apoc-mongodb-dependencies-4.1.0.2.jar  ... Done!
GDS to: C:\Users\<youruser>\Documents\neo4j\install\neo4j-graph-data-science-1.3.4-standalone.zip  ... Done!

Downloading Complete
```

Again, yes that means that you need to be able to execute powershell scripts/commands. That is a prerequisite anyway, no way around it. 

Do check that the sizes match with yours !
```
C:\Users\<youruser>\Documents\neo4j>dir install
...  18.509.757 apoc-4.1.0.2-all.jar
...   1.483.695 apoc-mongodb-dependencies-4.1.0.2.jar
...  10.848.418 apoc-nlp-dependencies-4.1.0.2.jar
... 148.825.602 neo4j-enterprise-4.1.3-windows.zip
...   6.707.618 neo4j-graph-data-science-1.3.4-standalone.zip
...  39.823.550 zulu11.41.23-ca-jre11.0.8-win_x64.zip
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
Moving APOC NLP Dependencies ... Done!
Moving APOC MongoDB Dependencies ... Done!
Moving GDS ... Done!

Unpacking Complete

C:\Users\<youruser>\Documents\neo4j>dir
...  <DIR>  install
...  <DIR>  neo4j-enterprise-4.1.3
...  <DIR>  scripts
...  <DIR>  zulu11.41.23-ca-jre11.0.8-win_x64

C:\Users\<youruser>\Documents\neo4j>dir neo4j-enterprise-4.1.3\plugins
...  18.509.757 apoc-4.1.0.2-all.jar
...   1.483.695 apoc-mongodb-dependencies-4.1.0.2.jar
...  10.848.418 apoc-nlp-dependencies-4.1.0.2.jar
...   7.352.127 neo4j-graph-data-science-1.3.4-standalone.jar
...       2.266 README.txt
```
With that done, it’s time for some basic customization ...

## Four - Settings

Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below (that you downloaded earlier) fixes what needs fixing. It also sets an initial password for the database. Default is **trinity** but you can pass your own on as an argument. Alternatively you can also modify the **neo4j.conf** and **apoc.conf** files manually, the statement shows all the changes you need to make.

```
C:\Users\<youruser>\Documents\neo4j>powershell -ExecutionPolicy Bypass -File scripts\settings.ps1 trinity
Changing Settings...
Setting the versions ... Done!
Adding config to  C:\Users\<youruser>\Documents\neo4j\neo4j-enterprise-4.1.3\conf\neo4j.conf
         * metrics.enabled=false
         * dbms.security.procedures.unrestricted=apoc.*,gds.*
         * dbms.logs.query.enabled=off
         * dbms.default_listen_address=0.0.0.0
         * dbms.memory.heap.initial_size=2048m
         * dbms.memory.heap.max_size=2048m
         * dbms.memory.pagecache.size=1g
         * dbms.tx_log.rotation.retention_policy=1G size
Done!
Adding config to  C:\Users\<youruser>\Documents\neo4j\neo4j-enterprise-4.1.3\conf\apoc.conf
         * apoc.export.file.enabled=true
         * apoc.import.file.enabled=true
Done!
Setting JAVA_HOME Environment Variable for this session ... Done!
Importing Neo4j Modules ... Done!
Setting neo4j initial password ... Changed password for user 'neo4j'.
0
Done!
```
Ready to start now ...

## Five - Starting

We are going to be running the database in **console** mode. That means that the command we are going to issue will continue running in the foreground (so do **not** close that terminal window unless you want to bring down the database). Normally speaking you don’t need a script for that. However, you do need to have the correct Java (**11** for Neo4j 4.x) set up, so while the alternative manual commands are shown below, there’s still a script (that you downloaded earlier) available to do it ...

```
C:\Users\<youruser>\Documents\neo4j>powershell -ExecutionPolicy Bypass -File scripts\start.ps1
Starting Neo4j!
Setting the versions ... Done!
APOC couln't set a URLStreamHandlerFactory since some other tool already did this (e.g. tomcat). This means you cannot use s3:// or hdfs:// style URLs in APOC. This is caused by a limitation of the JVM which we cannot fix.
2020-10-30 06:39:36.285+0000 INFO  Starting...
2020-10-30 06:39:38.865+0000 INFO  ======== Neo4j 4.1.3 ========
2020-10-30 06:39:48.872+0000 INFO  Called db.clearQueryCaches(): Query cache already empty.
2020-10-30 06:39:49.127+0000 INFO  Bolt enabled on 0.0.0.0:7687.
2020-10-30 06:39:49.664+0000 INFO  Remote interface available at http://localhost:7474/
2020-10-30 06:39:49.667+0000 INFO  Started.
```

Yes, that's quite an ugly message from APOC there. It's a known 4.1.x issue and it's being worked on. You can ignore it for the time being, all relevant functionality does work.

**Enjoy!**

**Alternative - 1**
```
C:\Users\<youruser>\Documents\neo4j>set JAVA_HOME=%CD%\zulu11.41.23-ca-jre11.0.8-win_x64
C:\Users\<youruser>\Documents\neo4j>set PATH=%JAVA_HOME%\bin;%PATH%
C:\Users\<youruser>\Documents\neo4j>neo4j-enterprise-4.1.3\bin\neo4j.bat console
APOC couln't set a URLStreamHandlerFactory since some other tool already did this (e.g. tomcat). This means you cannot use s3:// or hdfs:// style URLs in APOC. This is caused by a limitation of the JVM which we cannot fix.
2020-10-30 06:40:53.689+0000 INFO  Starting...
2020-10-30 06:40:56.270+0000 INFO  ======== Neo4j 4.1.3 ========
...
```

**Alternative - 2**
``` 
C:\Users\<youruser>\Documents\neo4j>scripts\environment.bat
C:\Users\<youruser>\Documents\neo4j>neo4j-enterprise-4.1.3\bin\neo4j.bat console
APOC couln't set a URLStreamHandlerFactory since some other tool already did this (e.g. tomcat). This means you cannot use s3:// or hdfs:// style URLs in APOC. This is caused by a limitation of the JVM which we cannot fix.
2020-10-30 06:42:03.958+0000 INFO  Starting...
2020-10-30 06:42:06.549+0000 INFO  ======== Neo4j 4.1.3 ========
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
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/version.ps1', 'scripts\version.ps1') }"
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/download.ps1', 'scripts\download.ps1') }"
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/unpack.ps1', 'scripts\unpack.ps1') }"
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/settings.ps1', 'scripts\settings.ps1') }"
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/start.ps1', 'scripts\start.ps1') }"
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/environment.bat', 'scripts\environment.bat') }"
```

**Installation**

The assumption is made that you are in a cmd window and have positioned yourself inside the **neo4j** folder (created in **Setup**).
```
powershell -ExecutionPolicy Bypass -File scripts\download.ps1
powershell -ExecutionPolicy Bypass -File scripts\unpack.ps1
powershell -ExecutionPolicy Bypass -File scripts\settings.ps1 trinity
```

**Alternative Setup + Installation**

On doing the review of the scripts, **Chris Skardon** also provided a script that does the whole setup and installation in one go.
```
mkdir neo4j
mkdir neo4j\scripts
cd neo4j
powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/Setup-Windows-Single.ps1', 'scripts\Setup-Windows-Single.ps1') }"
powershell -ExecutionPolicy Bypass -File scripts\Setup-Windows-Single.ps1 -password trinity
```

**Running**

Whereas **Setup** and **Installation** are only executed once, this one is repeated every time you want to start the database. The assumption is made that you are in a cmd window and have positioned yourself inside the **neo4j** folder (created in **Setup**).
```
powershell -ExecutionPolicy Bypass -File scripts\start.ps1
```
