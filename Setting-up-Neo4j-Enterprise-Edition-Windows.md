**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **4.3.4**

**Last Update**: 2021/09/24 - Neo4j 4.3.4, APOC 4.3.0.2, GDS 1.7.0

**BUG**: There's currently a pending issue with the APOC 4.3.0.2 redis dependency on Linux. Remove that jar from the plugins folder before starting the database.

**Important**: All of the below is executed in a regular (non-elevated) **powershell** window! If you or you organisation haven't jumped on the new open source [powershell](https://aka.ms/powershell) releases yet, it's about time. Seriously. The below has been tested with [version 7.1.4](https://github.com/PowerShell/PowerShell/releases/download/v7.1.4/PowerShell-7.1.4-win-x64.msi). It will work with the earlier proprietary versions too (that has not been tested but any powershell 5 and up is usually fine).

## One - Location Location Location

This document will assume everything (software, installation, database) is going to happen in a single **neo4j** folder (which is created below). This folder must reside in a location that is writable for the user with which you are logged on. No elevated rights will be needed (and try to avoid using an Administrator user). The **C:\users\<your user>\Documents** folder is perfect.

```
PS C:\Users\Your User> $PSVersionTable
Name                           Value
----                           -----
PSVersion                      7.1.4
...
PS C:\Users\Your User> cd .\Documents\
PS C:\Users\Your User\Documents> mkdir neo4j
PS C:\Users\Your User\Documents> mkdir .\neo4j\scripts
PS C:\Users\Your User\Documents> cd .\neo4j\
PS C:\Users\Your User\Documents\neo4j> Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy ByPass
PS C:\Users\Your User\Documents\neo4j>
```

Right, so setting the execution policy will allow you to excute scripts (this is sometimes blocked). And these are the scripts we are going to download and execute :
* [version.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/version.ps1)
* [download.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/download.ps1)
* [functions.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/functions.ps1)
* [unpack.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/unpack.ps1)
* [move.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/move.ps1)
* [settings.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/settings.ps1)
* [start.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/start.ps1)
* [environment.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/environment.ps1)
```
PS C:\Users\Your User\Documents\neo4j> $WebClient = New-Object System.Net.WebClient
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/version.ps1", (Get-Location).Path + "\scripts\version.ps1")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/download.ps1", (Get-Location).Path + "\scripts\download.ps1")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/functions.ps1", (Get-Location).Path + "\scripts\functions.ps1")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/unpack.ps1", (Get-Location).Path + "\scripts\unpack.ps1")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/move.ps1", (Get-Location).Path + "\scripts\move.ps1")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/settings.ps1", (Get-Location).Path + "\scripts\settings.ps1")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/start.ps1", (Get-Location).Path + "\scripts\start.ps1")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/environment.ps1", (Get-Location).Path + "\scripts\environment.ps1")
```

Do verify the sizes match up ...

```
PS C:\Users\Your User\Documents\neo4j> dir .\scripts\
... Length Name
... ------ ----
...   2564 download.ps1
...    320 environment.ps1
...   5856 functions.ps1
...   2029 move.ps1
...   2318 settings.ps1
...    867 start.ps1
...   1496 unpack.ps1
...    216 version.ps1
```

**Yes** it is possible to do things completely manual, however :
* This is quite error-prone and may eat up a great deal of time in a training or experiment
* If you can not run the scripts (because of limitations on your laptop) it’s unlikely that you’ll be able to run Neo4j anyway ... (the Desktop installation will very likely also fail to start a database).

So with the scripts in place we are ready for the next step ...

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/zulu11.50.19-ca-jre11.0.12-win_x64.zip](https://cdn.azul.com/zulu/bin/zulu11.50.19-ca-jre11.0.12-win_x64.zip)
Neo4j Enterprise Server | [install/neo4j-enterprise-4.3.4-windows.zip](https://neo4j.com/artifact.php?name=neo4j-enterprise-4.3.4-windows.zip)
APOC library | [install/apoc-4.3.0.2-all.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.3.0.2/apoc-4.3.0.2-all.jar)
APOC Couchbase dependencies | [install/apoc-couchbase-dependencies-4.3.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.3.0.2/apoc-couchbase-dependencies-4.3.0.2.jar)
APOC Email dependencies | [install/apoc-email-dependencies-4.3.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.3.0.2/apoc-email-dependencies-4.3.0.2.jar)
APOC MongoDB dependencies | [install/apoc-mongodb-dependencies-4.3.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.3.0.2/apoc-mongodb-dependencies-4.3.0.2.jar)
APOC NLP dependencies | [install/apoc-nlp-dependencies-4.3.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.3.0.2/apoc-nlp-dependencies-4.3.0.2.jar)
APOC Redis dependencies | [install/apoc-redis-dependencies-4.3.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.3.0.2/apoc-redis-dependencies-4.3.0.2.jar)
APOC XLS dependencies | [install/apoc-xls-dependencies-4.3.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.3.0.2/apoc-xls-dependencies-4.3.0.2.jar)
GDS library | [install/neo4j-graph-data-science-1.7.0-standalone.zip](https://s3-eu-west-1.amazonaws.com/com.neo4j.graphalgorithms.dist/graph-data-science/neo4j-graph-data-science-1.7.0-standalone.zip)

The instructions below will use a simple script to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
PS C:\Users\Your User\Documents\neo4j> .\scripts\download.ps1
Setting the versions ... Done!
Downloading - there is no progress indicator! Please be patient!
Creating 'install' folder ... Done!
Downloading neo4j to: C:\Users\Your User\Documents\neo4j\install\neo4j-enterprise-4.3.4-windows.zip  ... Done!
Downloading jre to: C:\Users\Your User\Documents\neo4j\install\zulu11.50.19-ca-jre11.0.12-win_x64.zip  ... Done!
Downloading gds to: C:\Users\Your User\Documents\neo4j\install\neo4j-graph-data-science-1.7.0-standalone.zip  ... Done!
Downloading apoc to: C:\Users\Your User\Documents\neo4j\install\apoc-4.3.0.2-all.jar  ... Done!
Downloading apoccouchbase to: C:\Users\Your User\Documents\neo4j\install\apoc-couchbase-dependencies-4.3.0.2.jar  ... Done!
Downloading apocemail to: C:\Users\Your User\Documents\neo4j\install\apoc-email-dependencies-4.3.0.2.jar  ... Done!
Downloading apocmongodb to: C:\Users\Your User\Documents\neo4j\install\apoc-mongodb-dependencies-4.3.0.2.jar  ... Done!
Downloading apocnlp to: C:\Users\Your User\Documents\neo4j\install\apoc-nlp-dependencies-4.3.0.2.jar  ... Done!
Downloading apocredis to: C:\Users\Your User\Documents\neo4j\install\apoc-redis-dependencies-4.3.0.2.jar  ... Done!
Downloading apocxls to: C:\Users\Your User\Documents\neo4j\install\apoc-xls-dependencies-4.3.0.2.jar  ... Done!

Downloading Complete
```

Do check that the sizes match with yours !

```
PS C:\Users\Your User\Documents\neo4j> dir .\install\

...    Length Name
...    ------ ----
...  23553822 apoc-4.3.0.2-all.jar
...  13429472 apoc-couchbase-dependencies-4.3.0.2.jar
...    709134 apoc-email-dependencies-4.3.0.2.jar
...   1483696 apoc-mongodb-dependencies-4.3.0.2.jar
...  10848419 apoc-nlp-dependencies-4.3.0.2.jar
...   5623391 apoc-redis-dependencies-4.3.0.2.jar
...  13956780 apoc-xls-dependencies-4.3.0.2.jar
... 157286506 neo4j-enterprise-4.3.4-windows.zip
...  34279129 neo4j-graph-data-science-1.7.0-standalone.zip
...  40461859 zulu11.50.19-ca-jre11.0.12-win_x64.zip
```

Next up ... unpacking the softwares ...

## Three - Unpacking the softwares

In this step, everything that is compressed will be unpacked. Typically that's the Neo4j software, the Java software and the Graph Data Science zip.

```
PS C:\Users\Your User\Documents\neo4j> .\scripts\unpack.ps1
Unpacking the downloads...
Setting the versions ... Done!
Unpacking neo4j to: C:\Users\Your User\Documents\neo4j\  ... Done!
Unpacking jre to: C:\Users\Your User\Documents\neo4j\  ... Done!
Unpacking gds to: C:\Users\Your User\Documents\neo4j\install  ... Done!

Unpacking Complete
```

## Four - Move plugins in place
With all the plugins now in jar form, it's time to move them into the plugins folder.

```
PS C:\Users\Your User\Documents\neo4j> .\scripts\move.ps1
Moving the plugins...
Setting the versions ... Done!
Moving gds to: C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\plugins  ... Done!
Moving apoc to: C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\plugins  ... Done!
Moving apoccouchbase to: C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\plugins  ... Done!
Moving apocemail to: C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\plugins  ... Done!
Moving apocmongodb to: C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\plugins  ... Done!
Moving apocnlp to: C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\plugins  ... Done!
Moving apocredis to: C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\plugins  ... Done!
Moving apocxls to: C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\plugins  ... Done!

Moving Complete
```

Do check that the sizes match with yours !

```
PS C:\Users\Your User\Documents\neo4j> dir .\neo4j-enterprise-4.3.4\plugins\

...   Length Name
...   ------ ----
... 23553822 apoc-4.3.0.2-all.jar
... 13429472 apoc-couchbase-dependencies-4.3.0.2.jar
...   709134 apoc-email-dependencies-4.3.0.2.jar
...  1483696 apoc-mongodb-dependencies-4.3.0.2.jar
... 10848419 apoc-nlp-dependencies-4.3.0.2.jar
...  5623391 apoc-redis-dependencies-4.3.0.2.jar
... 13956780 apoc-xls-dependencies-4.3.0.2.jar
... 38705786 neo4j-graph-data-science-1.7.0.jar
...     2266 README.txt
```

## Five - Settings

Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below fixes what needs fixing and also sets the initial password for the database to **trinity**. Alternatively you can also modify the **neo4j.conf** file manually, the statement shows all the changes you need to make.

```
PS C:\Users\Your User\Documents\neo4j> .\scripts\settings.ps1
Changing Settings...
Setting the versions ... Done!
Adding config to  C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\conf\neo4j.conf
         * metrics.enabled=true
         * metrics.csv.enabled=false
         * metrics.prometheus.enabled=false
         * metrics.graphite.enabled=false
         * metrics.jmx.enabled=true
         * dbms.logs.query.enabled=off
         * dbms.security.procedures.unrestricted=apoc.*,gds.*
         * dbms.default_listen_address=0.0.0.0
         * dbms.memory.heap.initial_size=2g
         * dbms.memory.heap.max_size=2g
         * dbms.memory.pagecache.size=1g
         * dbms.memory.transaction.global_max_size=2000m
         * dbms.tx_log.rotation.retention_policy=1G size
         * browser.remote_content_hostname_whitelist=*
Done!
Adding config to  C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\conf\apoc.conf
         * apoc.export.file.enabled=true
         * apoc.import.file.enabled=true
         * apoc.import.file.use_neo4j_config=true
Done!
Setting Java Environment for this session ... Done!
Importing Neo4j Modules ... Done!
Setting neo4j initial password ... Selecting JVM - Version:11.0.12, Name:OpenJDK 64-Bit Server VM, Vendor:Azul Systems, Inc.
Changed password for user 'neo4j'.
0
Done!

Settings Complete
```

It is important to note that if the changing of the password did not work, it's unlikely that the database start in the next step will.

## Six - Starting

We are going to be running the database in **console** mode. That means that the command we are going to issue will continue running in the foreground (so do **not** close that terminal window unless you want to bring down the database).

```
PS C:\Users\Your User\Documents\neo4j> .\scripts\start.ps1
Starting Neo4j!
Setting the versions ... Done!
Setting Java Environment for this session ... Done!
Importing Neo4j Modules ... Done!
Directories in use:
home:         C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4
config:       C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\conf
logs:         C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\logs
plugins:      C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\plugins
import:       C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\import
data:         C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\data
certificates: C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\certificates
licenses:     C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\licenses
run:          C:\Users\Your User\Documents\neo4j\neo4j-enterprise-4.3.4\run
Starting Neo4j.
2021-09-23 07:44:05.840+0000 INFO  Starting...
2021-09-23 07:44:08.157+0000 INFO  ======== Neo4j 4.3.4 ========
2021-09-23 07:44:27.177+0000 INFO  Called db.clearQueryCaches(): Query cache already empty.
2021-09-23 07:44:27.601+0000 INFO  Bolt enabled on [0:0:0:0:0:0:0:0]:7687.
2021-09-23 07:44:28.250+0000 INFO  Remote interface available at http://localhost:7474/
2021-09-23 07:44:28.252+0000 INFO  Started.
```

**Enjoy!**

Note that a CTRL-C will stop the database and that you **obviously** only have to repeat this final step to start the database again!

## Appendix - Just the commands

The observation has been made that it can be hard to correctly cut-and-paste the commands from in between the output and the explanation. Below you'll therefore find just the necessary commands.

**Setup**

The assumption is that you have positioned yourself in the location where the self-contained setup needs to go

```
mkdir neo4j
mkdir .\neo4j\scripts
cd .\neo4j\
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy ByPass
$WebClient = New-Object System.Net.WebClient
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/version.ps1", (Get-Location).Path + "\scripts\version.ps1")
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/download.ps1", (Get-Location).Path + "\scripts\download.ps1")
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/functions.ps1", (Get-Location).Path + "\scripts\functions.ps1")
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/unpack.ps1", (Get-Location).Path + "\scripts\unpack.ps1")
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/move.ps1", (Get-Location).Path + "\scripts\move.ps1")
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/settings.ps1", (Get-Location).Path + "\scripts\settings.ps1")
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/start.ps1", (Get-Location).Path + "\scripts\start.ps1")
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/environment.ps1", (Get-Location).Path + "\scripts\environment.ps1")
```

**Installation**

The assumption is that you have positioned yourself in the **neo4j** folder (created in **Setup**)
```
.\scripts\download.ps1
.\scripts\unpack.ps1
.\scripts\move.ps1
.\scripts\settings.ps1
```

**Running**

Whereas **Setup** and **Installation** are only executed once, this one is repeated every time you want to start the database. The assumption is that you have positioned yourself in the **neo4j** folder (created in **Setup**)

```
.\scripts\start.ps1
```
