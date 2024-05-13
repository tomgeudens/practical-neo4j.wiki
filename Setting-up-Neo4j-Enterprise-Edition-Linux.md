**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user single machine developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **4.4.33**, that is the LTS version

**Last Update**: 2024/05/13 - Neo4j 4.4.33, GDS 2.6.5, Java 11.0.23

## One - Location Location Location

This document will assume everything (software, installation, database) is going to happen in a single **neo4j** folder (which is created below). This folder must reside in a location that is writable for the user with which you are logged on. No elevated rights will be needed (and try to avoid using root). The **/home/<user>** folder is perfect.
```
<user>@<machine>:~$
<user>@<machine>:~$ mkdir neo4j
<user>@<machine>:~$ mkdir neo4j/scripts
<user>@<machine>:~$ cd neo4j
<user>@<machine>:~/neo4j$
```

Everything that follows will assume that you are positioned in the neo4j folder !

Now, six scripts need to be put in the scripts folder. You can download these from here :
* [version.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/version.sh)
* [download.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/download.sh)
* [unpack.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/unpack.sh)
* [move.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/move.sh)
* [settings.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/settings.sh)
* [environment.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/environment.sh)

```
<user>@<machine>:~/neo4j$ wget -O "scripts/version.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/version.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/download.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/download.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/unpack.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/unpack.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/move.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/move.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/settings.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/settings.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/environment.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/environment.sh
```
Do verify the sizes match up ...
```
<user>@<machine>:~/neo4j$ ls -l scripts/
...  479 ... download.sh
...  188 ... environment.sh
...  215 ... move.sh
... 2221 ... settings.sh
...  230 ... unpack.sh
...  113 ... version.sh
```

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/zulu11.72.19-ca-jre11.0.23-linux_x64.tar.gz](https://cdn.azul.com/zulu/bin/zulu11.72.19-ca-jre11.0.23-linux_x64.tar.gz)
Neo4j Enterprise Server | [install/neo4j-enterprise-4.4.33-unix.tar.gz](https://neo4j.com/artifact.php?name=neo4j-enterprise-4.4.33-unix.tar.gz)
GDS library | [install/neo4j-graph-data-science-2.6.5.zip](https://graphdatascience.ninja/neo4j-graph-data-science-2.6.5.zip)

The instructions below will use a simple script to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
<user>@<machine>:~/neo4j$ sh -x scripts/download.sh
<user>@<machine>:~/neo4j$ ls -l install/
... 222468564 ... neo4j-enterprise-4.4.33-unix.tar.gz
...  51664569 ... neo4j-graph-data-science-2.6.5.zip
...  43398860 ... zulu11.72.19-ca-jre11.0.23-linux_x64.tar.gz
```

Do check that the sizes match with yours !

## Three - Unpacking the softwares

In this step, everything that is compressed will be unpacked. Typically that's the Neo4j software, the Java software and the Graph Data Science zip.

```
<user>@<machine>:~/neo4j$ sh -x scripts/unpack.sh
+ tar -xzf install/zulu11.72.19-ca-jre11.0.23-linux_x64.tar.gz
+ tar -xzf install/neo4j-enterprise-4.4.33-unix.tar.gz
+ unzip -q install/neo4j-graph-data-science-2.6.5.zip -d install

<user>@<machine>:~/neo4j$ ls -l
... install
... neo4j-enterprise-4.4.33
... scripts
... zulu11.72.19-ca-jre11.0.23-linux_x64
```

## Four - Move plugins in place
With all the plugins now in jar form, it's time to move them into the plugins folder.

```
<user>@<machine>:~/neo4j$ sh -x scripts/move.sh
+ mv neo4j-enterprise-4.4.33/labs/apoc-4.4.0.27-core.jar neo4j-enterprise-4.4.33/plugins
+ mv install/neo4j-graph-data-science-2.6.5.jar neo4j-enterprise-4.4.33/plugins
```
And verify that things match up ...
```
<user>@<machine>:~/neo4j$ ls -l neo4j-enterprise-4.4.33/plugins/
... 16322810 ... apoc-4.4.0.27-core.jar
... 57323291 ... neo4j-graph-data-science-2.6.5.jar
...     2217 ... README.txt
```

With that done, it’s time for some basic customization ...


## Five - Settings
Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below (that you downloaded earlier) fixes what needs fixing and also sets the initial password for the database to **morpheus**. Alternatively you can also modify the **neo4j.conf** and **apoc.conf** files manually, the statement shows all the changes you need to make.

```
<user>@<machine>:~/neo4j$ sh -x scripts/settings.sh
Selecting JVM - Version:11.0.23+9-LTS, Name:OpenJDK 64-Bit Server VM, Vendor:Azul Systems, Inc.
Changed password for user 'neo4j'. IMPORTANT: this change will only take effect if performed before the database is started for the first time.

<user>@<machine>:~/neo4j$ tail -n 18 neo4j-enterprise-4.4.33/conf/neo4j.conf
metrics.enabled=true
metrics.namespaces.enabled=true
metrics.filter=*
metrics.csv.enabled=false
metrics.prometheus.enabled=false
metrics.graphite.enabled=false
metrics.jmx.enabled=true
dbms.security.procedures.unrestricted=apoc.*,gds.*
dbms.default_listen_address=0.0.0.0
dbms.logs.query.enabled=off
dbms.memory.heap.initial_size=2g
dbms.memory.heap.max_size=2g
dbms.memory.pagecache.size=1g
dbms.memory.transaction.global_max_size=2000m
dbms.tx_log.rotation.retention_policy=1G size
dbms.db.timezone=SYSTEM
dbms.logs.user.stdout_enabled=false
browser.remote_content_hostname_whitelist=*

<user>@<machine>:~/neo4j$ cat neo4j-enterprise-4.4.33/conf/apoc.conf
apoc.export.file.enabled=true
apoc.import.file.enabled=true
apoc.import.file.use_neo4j_config=true
```

Ready to start now ...

## Six - Starting
We are going to be running the database in console mode. That means that the command we are going to issue will continue running in the foreground (so do not close the shell unless you want to bring down the database). An important thing here is that you need to have the correct (11 for Neo4j 4.x.x) Java environment. And the final script you downloaded earlier does just that ...

```
<user>@<machine>:~/neo4j$ . ./scripts/environment.sh
<user>@<machine>:~/neo4j$ echo $JAVA_HOME
<yourlocation>/neo4j/zulu11.72.19-ca-jre11.0.23-linux_x64
<user>@<machine>:~/neo4j$ neo4j-enterprise-4.4.33/bin/neo4j console
Directories in use:
home:         /neo4j/neo4j-enterprise-4.4.33
config:       /neo4j/neo4j-enterprise-4.4.33/conf
logs:         /neo4j/neo4j-enterprise-4.4.33/logs
plugins:      /neo4j/neo4j-enterprise-4.4.33/plugins
import:       /neo4j/neo4j-enterprise-4.4.33/import
data:         /neo4j/neo4j-enterprise-4.4.33/data
certificates: /neo4j/neo4j-enterprise-4.4.33/certificates
licenses:     /neo4j/neo4j-enterprise-4.4.33/licenses
run:          /neo4j/neo4j-enterprise-4.4.33/run
Starting Neo4j.
2024-05-13 08:40:27.678+0200 INFO  Starting...
2024-05-13 08:40:27.939+0200 INFO  This instance is ServerId{xxxxxxxx} (xxxxxxxx-yyyy-zzzz-aaaa-bbbbbbbbbbbb)
2024-05-13 08:40:29.025+0200 INFO  ======== Neo4j 4.4.33 ========
2024-05-13 08:40:29.069+0200 INFO  Progress tracking: enabled
2024-05-13 08:40:29.069+0200 INFO  Memory usage guard: minimum estimate
2024-05-13 08:40:29.072+0200 INFO  GDS license file: null
2024-05-13 08:40:29.073+0200 INFO  GDS license state: unlicensed
2024-05-13 08:40:29.077+0200 INFO  Register GraphDataScience...
2024-05-13 08:40:29.090+0200 INFO  GraphDataScience registered.
2024-05-13 08:40:29.090+0200 INFO  Register GraphDataScienceExtras...
2024-05-13 08:40:29.090+0200 INFO  GraphDataScienceExtras registered.
2024-05-13 08:40:29.091+0200 INFO  Register MetricsFacade...
2024-05-13 08:40:29.091+0200 INFO  MetricsFacade registered.
2024-05-13 08:40:29.092+0200 INFO  Register legacy Task Store/ Registry...
2024-05-13 08:40:29.092+0200 INFO  Task Store/ Registry registered.
2024-05-13 08:40:29.092+0200 INFO  Register legacy User Log Registry...
2024-05-13 08:40:29.092+0200 INFO  User Log Registry registered.
2024-05-13 08:40:29.340+0200 INFO  GDS compatibility: for Neo4j Settings 5.x (placeholder) -- not available, for Neo4j Settings 4.4 -- available, selected: Neo4j Settings 4.4
2024-05-13 08:40:29.341+0200 INFO  GDS compatibility: for Neo4j 4.4 -- available, for Neo4j 5.11 (placeholder) -- not available, for Neo4j 5.12 (placeholder) -- not available, for Neo4j 5.13 (placeholder) -- not available, for Neo4j 5.14 (placeholder) -- not available, for Neo4j 5.15 (placeholder) -- not available, for Neo4j 5.16 (placeholder) -- not available, for Neo4j 5.17 (placeholder) -- not available, for Neo4j RC (placeholder) -- not available, for Neo4j 5.19 (placeholder) -- not available, selected: Neo4j 4.4
2024-05-13 08:40:41.155+0200 INFO  Bolt enabled on [0:0:0:0:0:0:0:0%0]:7687.
2024-05-13 08:40:41.870+0200 INFO  Remote interface available at http://localhost:7474/
2024-05-13 08:40:41.873+0200 INFO  id: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
2024-05-13 08:40:41.873+0200 INFO  name: system
2024-05-13 08:40:41.873+0200 INFO  creationDate: 2024-05-13T08:40:29.719+02:00
2024-05-13 08:40:41.873+0200 INFO  Started.
```

Don't worry about that ulimit **WARNING** if you get it. That's a production concern, not something to worry about for this setup.

**Enjoy!**

## Appendix - Just the commands

The observation has been made that it can be hard to correctly cut-and-paste the commands from in between the output and the explanation. Below you'll therefore find just the necessary commands.

**Setup**

The assumption is that you have positioned yourself in the location where the self-contained setup needs to go

```
mkdir neo4j
mkdir neo4j/scripts
cd neo4j
wget -O "scripts/version.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/version.sh
wget -O "scripts/download.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/download.sh
wget -O "scripts/unpack.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/unpack.sh
wget -O "scripts/move.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/move.sh
wget -O "scripts/settings.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/settings.sh
wget -O "scripts/environment.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/linux/environment.sh
```

**Installation**

The assumption is that you have positioned yourself in the **neo4j** folder (created in **Setup**)
```
sh -x scripts/download.sh
sh -x scripts/unpack.sh
sh -x scripts/move.sh
sh -x scripts/settings.sh
```

**Running**

Whereas **Setup** and **Installation** are only executed once, this one is repeated every time you want to start the database. The assumption is that you have positioned yourself in the **neo4j** folder (created in **Setup**)

```
. ./scripts/environment.sh
neo4j-enterprise-4.4.33/bin/neo4j console
```
