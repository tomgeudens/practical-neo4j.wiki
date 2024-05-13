**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **4.4.33**, that is the LTS version

**Last Update**: 2024/05/13 - Neo4j 4.4.33, GDS 2.6.5, Java 11.0.23

**Important** : All of the below is executed in the Terminal app !

## One - Location Location Location

This document will assume everything (software, installation, database) is going to happen in a single **neo4j** folder (which is created below). This folder must reside in a location that is writable for the user with which you are logged on. No elevated rights will be needed (and try to avoid using root). The **/Users/youruser** folder is perfect.
```
<machine>:~ <user>$
<machine>:~ <user>$ mkdir neo4j
<machine>:~ <user>$ mkdir neo4j/scripts
<machine>:~ <user>$ cd neo4j
<machine>:neo4j <user>$
```

Everything that follows will assume that you are positioned in the neo4j folder !

Now, six scripts need to be put in the scripts folder. You can download these from here :
* [version.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/version.sh)
* [download.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/download.sh)
* [unpack.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/unpack.sh)
* [move.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/move.sh)
* [settings.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/settings.sh)
* [environment.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/environment.sh)

```
<machine>:neo4j <user>$ curl -o "scripts/version.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/version.sh
<machine>:neo4j <user>$ curl -o "scripts/download.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/download.sh
<machine>:neo4j <user>$ curl -o "scripts/unpack.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/unpack.sh
<machine>:neo4j <user>$ curl -o "scripts/move.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/move.sh
<machine>:neo4j <user>$ curl -o "scripts/settings.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/settings.sh
<machine>:neo4j <user>$ curl -o "scripts/environment.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/environment.sh
```
Do verify the sizes match up ...
```
<machine>:neo4j <user>$ ls -l scripts/
...  484 ... download.sh
...  189 ... environment.sh
...  215 ... move.sh
... 2222 ... settings.sh
...  228 ... unpack.sh
...  113 ... version.sh
```

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/zulu11.72.19-ca-jre11.0.23-macosx_x64.zip](https://cdn.azul.com/zulu/bin/zulu11.72.19-ca-jre11.0.23-macosx_x64.zip)
Neo4j Enterprise Server | [install/neo4j-enterprise-4.4.33-unix.tar.gz](https://neo4j.com/artifact.php?name=neo4j-enterprise-4.4.33-unix.tar.gz)
GDS library | [install/neo4j-graph-data-science-2.6.5.zip](https://graphdatascience.ninja/neo4j-graph-data-science-2.6.5.zip)

The instructions below will use a simple script to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
<machine>:neo4j <user>$ sh -x scripts/download.sh
<machine>:neo4j <user>$ ls -l install/
...  222468564 ... neo4j-enterprise-4.4.33-unix.tar.gz
...   51664569 ... neo4j-graph-data-science-2.6.5.zip
...   39963955 ... zulu11.72.19-ca-jre11.0.23-macosx_x64.zip
```

Do check that the sizes match with yours !

## Three - Unpacking the softwares

In this step, everything that is compressed will be unpacked. Typically that's the Neo4j software, the Java software and the Graph Data Science zip.

```
<machine>:neo4j <user>$ sh -x scripts/unpack.sh
+ unzip -q install/zulu11.72.19-ca-jre11.0.23-macosx_x64.zip
+ tar -xzf install/neo4j-enterprise-4.4.33-unix.tar.gz
+ unzip -q install/neo4j-graph-data-science-2.6.5.zip -d install

<machine>:neo4j <user>$ ls -l
... install
... neo4j-enterprise-4.4.33
... scripts
... zulu11.72.19-ca-jre11.0.23-macosx_x64
```

## Four - Move plugins in place
With all the plugins now in jar form, it's time to move them into the plugins folder.

```
<machine>:neo4j <user>$ sh -x scripts/move.sh
+ mv neo4j-enterprise-4.4.33/labs/apoc-4.4.0.27-core.jar neo4j-enterprise-4.4.33/plugins
+ mv install/neo4j-graph-data-science-2.6.5.jar neo4j-enterprise-4.4.33/plugins
```
And verify that things match up ...
```
<machine>:neo4j <user>$ ls -l neo4j-enterprise-4.4.33/plugins/
...      2217 ... README.txt
...  16322810 ... apoc-4.4.0.27-core.jar
...  58314528 ... neo4j-graph-data-science-2.6.5.jar
```

With that done, it’s time for some basic customization ...

## Five - Settings
Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below (that you downloaded earlier) fixes what needs fixing and also sets the initial password for the database to **morpheus**. Alternatively you can also modify the **neo4j.conf** and **apoc.conf** files manually, the statement shows all the changes you need to make.

```
<machine>:neo4j <user>$ sh -x scripts/settings.sh
Selecting JVM - Version:11.0.23+9-LTS, Name:OpenJDK 64-Bit Server VM, Vendor:Azul Systems, Inc.
Changed password for user 'neo4j'. IMPORTANT: this change will only take effect if performed before the database is started for the first time.

<machine>:neo4j <user>$ tail -n 18 neo4j-enterprise-4.4.33/conf/neo4j.conf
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

<machine>:neo4j <user>$ cat neo4j-enterprise-4.4.33/conf/apoc.conf 
apoc.export.file.enabled=true
apoc.import.file.enabled=true
apoc.import.file.use_neo4j_config=true
```

Ready to start now ...

## Six - Starting
We are going to be running the database in console mode. That means that the command we are going to issue will continue running in the foreground (so do not close the Terminal app unless you want to bring down the database). An important thing here is that you need to have the correct (11 for Neo4j 4.x.x) Java environment. And the final script you downloaded earlier does just that ...

```
<machine>:neo4j <user>$ . ./scripts/environment.sh
<machine>:neo4j <user>$ echo $JAVA_HOME
<yourlocation>/neo4j/zulu11.72.19-ca-jre11.0.23-macosx_x64
<machine>:neo4j <user>$ neo4j-enterprise-4.4.33/bin/neo4j console
Directories in use:
home:         <yourlocation>/neo4j/neo4j-enterprise-4.4.33
config:       <yourlocation>/neo4j/neo4j-enterprise-4.4.33/conf
logs:         <yourlocation>/neo4j/neo4j-enterprise-4.4.33/logs
plugins:      <yourlocation>/neo4j/neo4j-enterprise-4.4.33/plugins
import:       <yourlocation>/neo4j/neo4j-enterprise-4.4.33/import
data:         <yourlocation>/neo4j/neo4j-enterprise-4.4.33/data
certificates: <yourlocation>/neo4j/neo4j-enterprise-4.4.33/certificates
licenses:     <yourlocation>/neo4j/neo4j-enterprise-4.4.33/licenses
run:          <yourlocation>/neo4j/neo4j-enterprise-4.4.33/run
Starting Neo4j.
2024-05-13 08:08:57.669+0200 INFO  Starting...
2024-05-13 08:08:58.025+0200 INFO  This instance is ServerId{xxxxxxxx} (xxxxxxxx-yyyy-zzzz-aaaa-bbbbbbbbbbbb)
2024-05-13 08:08:59.596+0200 INFO  ======== Neo4j 4.4.33 ========
2024-05-13 08:08:59.648+0200 INFO  Progress tracking: enabled
2024-05-13 08:08:59.648+0200 INFO  Memory usage guard: minimum estimate
2024-05-13 08:08:59.654+0200 INFO  GDS license file: null
2024-05-13 08:08:59.654+0200 INFO  GDS license state: unlicensed
2024-05-13 08:08:59.661+0200 INFO  Register GraphDataScience...
2024-05-13 08:08:59.684+0200 INFO  GraphDataScience registered.
2024-05-13 08:08:59.684+0200 INFO  Register GraphDataScienceExtras...
2024-05-13 08:08:59.685+0200 INFO  GraphDataScienceExtras registered.
2024-05-13 08:08:59.685+0200 INFO  Register MetricsFacade...
2024-05-13 08:08:59.685+0200 INFO  MetricsFacade registered.
2024-05-13 08:08:59.686+0200 INFO  Register legacy Task Store/ Registry...
2024-05-13 08:08:59.686+0200 INFO  Task Store/ Registry registered.
2024-05-13 08:08:59.686+0200 INFO  Register legacy User Log Registry...
2024-05-13 08:08:59.686+0200 INFO  User Log Registry registered.
2024-05-13 08:09:00.022+0200 INFO  GDS compatibility: for Neo4j Settings 5.x (placeholder) -- not available, for Neo4j Settings 4.4 -- available, selected: Neo4j Settings 4.4
2024-05-13 08:09:00.022+0200 INFO  GDS compatibility: for Neo4j 4.4 -- available, for Neo4j 5.11 (placeholder) -- not available, for Neo4j 5.12 (placeholder) -- not available, for Neo4j 5.13 (placeholder) -- not available, for Neo4j 5.14 (placeholder) -- not available, for Neo4j 5.15 (placeholder) -- not available, for Neo4j 5.16 (placeholder) -- not available, for Neo4j 5.17 (placeholder) -- not available, for Neo4j RC (placeholder) -- not available, for Neo4j 5.19 (placeholder) -- not available, selected: Neo4j 4.4
2024-05-13 08:09:17.973+0200 INFO  Bolt enabled on [0:0:0:0:0:0:0:0]:7687.
2024-05-13 08:09:18.949+0200 INFO  Remote interface available at http://localhost:7474/
2024-05-13 08:09:18.953+0200 INFO  id: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
2024-05-13 08:09:18.953+0200 INFO  name: system
2024-05-13 08:09:18.953+0200 INFO  creationDate: 2024-05-13T08:07:20.602+02:00
2024-05-13 08:09:18.954+0200 INFO  Started.
```

**Enjoy!**

## Appendix - Just the commands

The observation has been made that it can be hard to correctly cut-and-paste the commands from in between the output and the explanation. Below you'll therefore find just the necessary commands.

**Setup**

The assumption is that you have positioned yourself in the location where the self-contained setup needs to go

```
mkdir neo4j
mkdir neo4j/scripts
cd neo4j
curl -o "scripts/version.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/version.sh
curl -o "scripts/download.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/download.sh
curl -o "scripts/unpack.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/unpack.sh
curl -o "scripts/move.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/move.sh
curl -o "scripts/settings.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/settings.sh
curl -o "scripts/environment.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/environment.sh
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
