**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user single machine developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **4.4.27**, that is the LTS version

**Last Update**: 2023/11/16 - Neo4j 4.4.27, GDS 2.5.3, Java 11.0.21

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
Java JRE | [install/zulu11.68.17-ca-jre11.0.21-linux_x64.tar.gz](https://cdn.azul.com/zulu/bin/zulu11.68.17-ca-jre11.0.21-linux_x64.tar.gz)
Neo4j Enterprise Server | [install/neo4j-enterprise-4.4.27-unix.tar.gz](https://neo4j.com/artifact.php?name=neo4j-enterprise-4.4.27-unix.tar.gz)
GDS library | [install/neo4j-graph-data-science-2.5.3.zip](https://graphdatascience.ninja/neo4j-graph-data-science-2.5.3.zip)

The instructions below will use a simple script to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
<user>@<machine>:~/neo4j$ sh -x scripts/download.sh
<user>@<machine>:~/neo4j$ ls -l install/
... 221892677 ... neo4j-enterprise-4.4.27-unix.tar.gz
...  51664062 ... neo4j-graph-data-science-2.5.3.zip
...  43289196 ... zulu11.68.17-ca-jre11.0.21-linux_x64.tar.gz
```

Do check that the sizes match with yours !

## Three - Unpacking the softwares

In this step, everything that is compressed will be unpacked. Typically that's the Neo4j software, the Java software and the Graph Data Science zip.

```
<user>@<machine>:~/neo4j$ sh -x scripts/unpack.sh
+ tar -xzf install/zulu11.68.17-ca-jre11.0.21-linux_x64.tar.gz
+ tar -xzf install/neo4j-enterprise-4.4.27-unix.tar.gz
+ unzip -q install/neo4j-graph-data-science-2.5.3.zip -d install

<user>@<machine>:~/neo4j$ ls -l
... install
... neo4j-enterprise-4.4.27
... scripts
... zulu11.68.17-ca-jre11.0.21-linux_x64
```

## Four - Move plugins in place
With all the plugins now in jar form, it's time to move them into the plugins folder.

```
<user>@<machine>:~/neo4j$ sh -x scripts/move.sh
+ mv neo4j-enterprise-4.4.27/labs/apoc-4.4.0.23-core.jar neo4j-enterprise-4.4.27/plugins
+ mv install/neo4j-graph-data-science-2.5.3.jar neo4j-enterprise-4.4.27/plugins
```
And verify that things match up ...
```
<user>@<machine>:~/neo4j$ ls -l neo4j-enterprise-4.4.27/plugins/
... 16204774 ... apoc-4.4.0.23-core.jar
... 57975511 ... neo4j-graph-data-science-2.5.3.jar
...     2217 ... README.txt
```

With that done, it’s time for some basic customization ...


## Five - Settings
Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below (that you downloaded earlier) fixes what needs fixing and also sets the initial password for the database to **morpheus**. Alternatively you can also modify the **neo4j.conf** and **apoc.conf** files manually, the statement shows all the changes you need to make.

```
<user>@<machine>:~/neo4j$ sh -x scripts/settings.sh
Selecting JVM - Version:11.0.21+9-LTS, Name:OpenJDK 64-Bit Server VM, Vendor:Azul Systems, Inc.
Changed password for user 'neo4j'. IMPORTANT: this change will only take effect if performed before the database is started for the first time.

<user>@<machine>:~/neo4j$ tail -n 18 neo4j-enterprise-4.4.27/conf/neo4j.conf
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

<user>@<machine>:~/neo4j$ cat neo4j-enterprise-4.4.27/conf/apoc.conf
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
<yourlocation>/neo4j/zulu11.68.17-ca-jre11.0.21-linux_x64
<user>@<machine>:~/neo4j$ neo4j-enterprise-4.4.27/bin/neo4j console
Directories in use:
home:         /neo4j/neo4j-enterprise-4.4.27
config:       /neo4j/neo4j-enterprise-4.4.27/conf
logs:         /neo4j/neo4j-enterprise-4.4.27/logs
plugins:      /neo4j/neo4j-enterprise-4.4.27/plugins
import:       /neo4j/neo4j-enterprise-4.4.27/import
data:         /neo4j/neo4j-enterprise-4.4.27/data
certificates: /neo4j/neo4j-enterprise-4.4.27/certificates
licenses:     /neo4j/neo4j-enterprise-4.4.27/licenses
run:          /neo4j/neo4j-enterprise-4.4.27/run
Starting Neo4j.
2023-11-16 06:24:34.284+0000 INFO  Starting...
2023-11-16 06:24:34.834+0000 INFO  This instance is ServerId{xxxxxxxx} (xxxxxxxx-yyyy-zzzz-aaaa-bbbbbbbbbbbb)
2023-11-16 06:24:37.072+0000 INFO  ======== Neo4j 4.4.27 ========
2023-11-16 06:24:37.140+0000 INFO  Progress tracking: enabled
2023-11-16 06:24:37.141+0000 INFO  Memory usage guard: minimum estimate
2023-11-16 06:24:37.143+0000 INFO  GDS license file: null
2023-11-16 06:24:37.144+0000 INFO  GDS license state: unlicensed
2023-11-16 06:24:37.145+0000 INFO  Arrow write back: disabled
2023-11-16 06:24:37.148+0000 INFO  Register GraphDataScience...
2023-11-16 06:24:37.169+0000 INFO  GraphDataScience registered.
2023-11-16 06:24:37.170+0000 INFO  Register GraphDataScienceExtras...
2023-11-16 06:24:37.171+0000 INFO  GraphDataScienceExtras registered.
2023-11-16 06:24:37.172+0000 INFO  Register legacy Task Store/ Registry...
2023-11-16 06:24:37.173+0000 INFO  Task Store/ Registry registered.
2023-11-16 06:24:37.173+0000 INFO  Register legacy User Log Registry...
2023-11-16 06:24:37.174+0000 INFO  User Log Registry registered.
2023-11-16 06:24:37.674+0000 INFO  GDS compatibility: for Neo4j Settings 5.x (placeholder) -- not available, for Neo4j Settings 4.4 -- available, selected: Neo4j Settings 4.4
2023-11-16 06:24:37.674+0000 INFO  GDS compatibility: for Neo4j 4.4 -- available, for Neo4j 5.6 (placeholder) -- not available, for Neo4j 5.7 (placeholder) -- not available, for Neo4j 5.8 (placeholder) -- not available, for Neo4j 5.9 (placeholder) -- not available, for Neo4j 5.10 (placeholder) -- not available, for Neo4j 5.11 (placeholder) -- not available, for Neo4j 5.12 (placeholder) -- not available, for Neo4j 5.13 (placeholder) -- not available, selected: Neo4j 4.4
2023-11-16 06:24:59.354+0000 INFO  Bolt enabled on [0:0:0:0:0:0:0:0%0]:7687.
2023-11-16 06:25:00.646+0000 INFO  Remote interface available at http://localhost:7474/
2023-11-16 06:25:00.651+0000 INFO  id: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
2023-11-16 06:25:00.651+0000 INFO  name: system
2023-11-16 06:25:00.652+0000 INFO  creationDate: 2023-11-16T06:24:38.41Z
2023-11-16 06:25:00.652+0000 INFO  Started.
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
neo4j-enterprise-4.4.27/bin/neo4j console
```
