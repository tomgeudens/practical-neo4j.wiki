**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for calendar version **2025.10.1** (enterprise edition)

```
         (__) 
         (oo) 
  /-------\/ 
 / |     ||
*  ||----||  
   ^^    ^^   
```
**Last Update**: 2025/11/02 - Neo4j 2025.10.1, GDS 2.23.0, Java 21.0.9

**Important**: All of the below is executed in a regular (non-elevated) **powershell** window! If you or you organisation haven't jumped on the new open source [powershell](https://aka.ms/powershell) releases yet, it's about time. Seriously. The below has been tested with [version 7.5.4](https://github.com/PowerShell/PowerShell/releases/download/v7.5.4/PowerShell-7.5.4-win-x64.msi). It will work with the earlier proprietary versions too (that has not been tested but any powershell 5 and up is usually fine).

## One - Location Location Location

This document will assume everything (software, installation, database) is going to happen in a single **neo4j** folder (which is created below). This folder must reside in a location that is writable for the user with which you are logged on. No elevated rights will be needed (and try to avoid using an Administrator user). The **C:\users\<your user>\Documents** folder is perfect.

```
PS C:\Users\Your User> $PSVersionTable
Name                           Value
----                           -----
PSVersion                      7.5.4
...
PS C:\Users\Your User> cd .\Documents\
PS C:\Users\Your User\Documents> mkdir neo4j
PS C:\Users\Your User\Documents> mkdir .\neo4j\scripts
PS C:\Users\Your User\Documents> cd .\neo4j\
PS C:\Users\Your User\Documents\neo4j> Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy ByPass
PS C:\Users\Your User\Documents\neo4j>
```

Right, so setting the execution policy will allow you to excute scripts (this is sometimes blocked). And these are the scripts we are going to download and execute :
* [download.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/download.ps1)
* [environment.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/environment.ps1)
* [move.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/move.ps1)
* [settings.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/settings.ps1)
* [start.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/start.ps1)
* [unpack.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/unpack.ps1)
* [version.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/version.ps1)

```
PS C:\Users\Your User\Documents\neo4j> $WebClient = New-Object System.Net.WebClient
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/download.ps1", (Get-Location).Path + "\scripts\download.ps1")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/environment.ps1", (Get-Location).Path + "\scripts\environment.ps1")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/move.ps1", (Get-Location).Path + "\scripts\move.ps1")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/settings.ps1", (Get-Location).Path + "\scripts\settings.ps1")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/start.ps1", (Get-Location).Path + "\scripts\start.ps1")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/unpack.ps1", (Get-Location).Path + "\scripts\unpack.ps1")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/version.ps1", (Get-Location).Path + "\scripts\version.ps1")
```

Do verify the sizes match up ...

```
PS C:\Users\Your User\Documents\neo4j> dir .\scripts\
... Length Name
... ------ ----
...   2819 download.ps1
...    396 environment.ps1
...   1367 move.ps1
...   2473 settings.ps1
...    396 start.ps1
...   1525 unpack.ps1
...    290 version.ps1
```

**Yes** it is possible to do things completely manual, however :
* This is quite error-prone and may eat up a great deal of time in a training or experiment
* If you can not run the scripts (because of limitations on your laptop) it’s unlikely that you’ll be able to run Neo4j anyway ... (the Desktop installation will very likely also fail to start a database).

So with the scripts in place we are ready for the next step ...

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/OpenJDK17U-jre_x64_windows_hotspot_21.0.9_10.zip](https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.9%2B10/OpenJDK21U-jre_x64_windows_hotspot_21.0.9_10.zip)
Neo4j Enterprise Server | [install/neo4j-enterprise-2025.10.1-windows.zip](https://neo4j.com/artifact.php?name=neo4j-enterprise-2025.10.1-windows.zip)
GDS library | [install/neo4j-graph-data-science-2.23.0.zip](https://graphdatascience.ninja/neo4j-graph-data-science-2.23.0.zip)

The instructions below will use a simple script to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
PS C:\Users\Your User\Documents\neo4j> .\scripts\download.ps1
Setting the versions ... Done!
Downloading - there is no progress indicator! Please be patient!
Creating 'install' folder ... Done!
Downloading neo4j to: C:\Users\Your User\Documents\neo4j\install\neo4j-enterprise-2025.10.1-windows.zip  ... Done!
Downloading jre to: C:\Users\Your User\Documents\neo4j\install\OpenJDK21U-jre_x64_windows_hotspot_21.0.9_10.zip  ... Done!
Downloading gds to: C:\Users\Your User\Documents\neo4j\install\neo4j-graph-data-science-2.23.0.zip  ... Done!

Downloading Complete
```

Do check that the sizes match with yours !

```
PS C:\Users\Your User\Documents\neo4j> dir .\install\

...    Length Name
...    ------ ----
... 336785355 neo4j-enterprise-2025.10.1-windows.zip
...  ________ neo4j-graph-data-science-2.23.0.zip
...  48957446 OpenJDK21U-jre_x64_windows_hotspot_21.0.9_10.zip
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
Setting the versions ... Done!
Moving the plugins...
Moving gds to: C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1\plugins  ... Done!
Moving apoc-core to: C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1\plugins  ... Done!

Moving Complete
```

Do check that the sizes match with yours !

```
PS C:\Users\Your User\Documents\neo4j> dir .\neo4j-enterprise-2025.10.1\plugins\
...   Length Name
...   ------ ----
...  3116500 apoc-2025.10.1-core.jar
... 64751518 neo4j-graph-data-science-2.23.0.jar
...     2266 README.txt
```

## Five - Settings

Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below fixes what needs fixing and also sets the initial password for the database to **morpheus**. Alternatively you can also modify the **neo4j.conf** file manually, the statement shows all the changes you need to make.

```
PS C:\Users\Your User\Documents\neo4j> .\scripts\settings.ps1
Setting the versions ... Done!
Adding config to  C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1\conf\neo4j.conf
         * # Custom - Generic
         * server.config.strict_validation.enabled=false
         *
         * # Custom - Metrics
         * server.metrics.enabled=true
         * server.metrics.filter=*
         * server.metrics.csv.enabled=false
         * server.metrics.prometheus.enabled=false
         * server.metrics.graphite.enabled=false
         * server.metrics.jmx.enabled=true
         *
         * # Custom - Query Log
         * db.logs.query.enabled=OFF
         *
         * # Custom - Miscellaneous
         * dbms.db.timezone=SYSTEM
         * dbms.security.procedures.unrestricted=apoc*,gds*
         * browser.remote_content_hostname_whitelist=*
         *
         * # Custom - Memory
         * server.memory.heap.initial_size=2g
         * server.memory.heap.max_size=2g
         * server.memory.pagecache.size=1g
         * dbms.memory.transaction.total.max=2000m
         * db.memory.transaction.max=1g
         *
         * # Custom - Network Settings
         * server.default_listen_address=0.0.0.0
         * # no usage data collection please
         * dbms.usage_report.enabled=false
Done!
Adding config to  C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1\conf\apoc.conf
         * apoc.export.file.enabled=true
         * apoc.import.file.enabled=true
         * apoc.import.file.use_neo4j_config=true
Done!
Importing Neo4j Modules ... Done!
Setting neo4j initial password ... Changed password for user 'neo4j'. IMPORTANT: this change will only take effect if performed before the database is started for the first time.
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
Importing Neo4j Modules ... Done!
Directories in use:
home:         C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1
config:       C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1\conf
logs:         C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1\logs
plugins:      C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1\plugins
import:       C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1\import
data:         C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1\data
certificates: C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1\certificates
licenses:     C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1\licenses
run:          C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1\run
Starting Neo4j.
2025-11-02 10:29:57.025+0000 INFO  Logging config in use: File 'C:\Users\Your User\Documents\neo4j\neo4j-enterprise-2025.10.1\conf\user-logs.xml'
2025-11-02 10:29:57.031+0000 INFO  The license agreement was accepted with environment variable NEO4J_ACCEPT_LICENSE_AGREEMENT=yes when the Software was started.


2025-11-02 10:29:57.135+0000 INFO  Starting...
2025-11-02T10:29:57.580138900Z main WARN The use of package scanning to locate Log4j plugins is deprecated.
Please remove the `packages` attribute from your configuration file.
See https://logging.apache.org/log4j/2.x/faq.html#package-scanning for details.
2025-11-02 10:29:58.639+0000 INFO  ======== Neo4j 2025.10.1 ========
2025-11-02 10:29:58.740+0000 INFO  This instance is ServerId{xxxxxxxx} (xxxxxxxx-yyyy-zzzz-aaaa-bbbbbbbbbbbb)
2025-11-02 10:29:58.806+0000 INFO  Prometheus: disabled GDS Metrics Server: disabled
2025-11-02 10:29:58.807+0000 WARN  GDS metrics disabled
2025-11-02 10:29:58.810+0000 WARN  [gds] The configuration gds.model.store_location is missing.
2025-11-02 10:29:58.813+0000 INFO  Progress tracking: enabled
2025-11-02 10:29:58.814+0000 INFO  Memory usage guard: minimum estimate
2025-11-02 10:29:58.816+0000 INFO  Register GDS Memory Facade...
2025-11-02 10:29:58.816+0000 INFO  GDS Memory Facade registered.
2025-11-02 10:29:58.821+0000 INFO  Building Graph Data Science extension...
2025-11-02 10:29:58.822+0000 INFO  Register Graph Data Science...
2025-11-02 10:29:58.823+0000 INFO  Graph Data Science registered.
2025-11-02 10:29:58.823+0000 INFO  Register Metrics...
2025-11-02 10:29:58.824+0000 INFO  Metrics registered.
2025-11-02 10:29:58.824+0000 INFO  Register Task Registry Factory...
2025-11-02 10:29:58.824+0000 INFO  Task Registry Factory registered.
2025-11-02 10:29:58.824+0000 INFO  Register Task Store...
2025-11-02 10:29:58.825+0000 INFO  Task Store registered.
2025-11-02 10:29:58.825+0000 INFO  Register User Log Registry Factory...
2025-11-02 10:29:58.825+0000 INFO  User Log Registry Factory registered.
2025-11-02 10:29:58.825+0000 INFO  Register License State...
2025-11-02 10:29:58.826+0000 INFO  License State registered.
2025-11-02 10:29:58.826+0000 INFO  Register Model Catalog...
2025-11-02 10:29:58.826+0000 INFO  Model Catalog registered.
2025-11-02 10:29:58.826+0000 INFO  Graph Data Science extension built.
2025-11-02 10:29:58.826+0000 INFO  Building Graph Data Science Extras extension...
2025-11-02 10:29:58.827+0000 INFO  Register Graph Data Science Extras...
2025-11-02 10:29:58.827+0000 INFO  Graph Data Science Extras registered.
2025-11-02 10:29:58.827+0000 INFO  Graph Data Science Extras extension built.
2025-11-02 10:29:59.283+0000 INFO  Resolved endpoints with LIST{endpoints:'[localhost:6000]'} to '[localhost:6000]'
2025-11-02 10:29:59.390+0000 INFO  Resolved endpoints with LIST{endpoints:'[localhost:6000]'} to '[localhost:6000]'
2025-11-02 10:30:00.567+0000 INFO  Default database 'neo4j' is created
2025-11-02 10:30:02.204+0000 INFO  Bolt enabled on 0.0.0.0:7687.
2025-11-02 10:30:02.205+0000 INFO  Bolt (Routing) enabled on 0.0.0.0:7688.
2025-11-02 10:30:02.783+0000 INFO  HTTP enabled on 0.0.0.0:7474.
2025-11-02 10:30:02.783+0000 INFO  Remote interface available at http://localhost:7474/
2025-11-02 10:30:02.784+0000 INFO  id: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
2025-11-02 10:30:02.785+0000 INFO  name: system
2025-11-02 10:30:02.785+0000 INFO  creationDate: 2025-11-02T11:29:59.864+01:00
2025-11-02 10:30:02.785+0000 INFO  Started.
```

Don't worry about the following (possible) issues:

--> None at the moment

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
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/download.ps1", (Get-Location).Path + "\scripts\download.ps1")
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/environment.ps1", (Get-Location).Path + "\scripts\environment.ps1")
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/move.ps1", (Get-Location).Path + "\scripts\move.ps1")
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/settings.ps1", (Get-Location).Path + "\scripts\settings.ps1")
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/start.ps1", (Get-Location).Path + "\scripts\start.ps1")
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/unpack.ps1", (Get-Location).Path + "\scripts\unpack.ps1")
$WebClient.DownloadFile("https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/calver/ee/windows/version.ps1", (Get-Location).Path + "\scripts\version.ps1")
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
