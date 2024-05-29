**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user single machine developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **5.20.0**

**Last Update**: 2024/05/29 - Neo4j 5.20.0, GDS 2.6.7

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
* [version.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/version.sh)
* [download.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/download.sh)
* [unpack.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/unpack.sh)
* [move.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/move.sh)
* [settings.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/settings.sh)
* [environment.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/environment.sh)

```
<user>@<machine>:~/neo4j$ wget -O "scripts/version.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/version.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/download.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/download.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/unpack.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/unpack.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/move.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/move.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/settings.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/settings.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/environment.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/environment.sh
```
Do verify the sizes match up ...
```
<user>@<machine>:~/neo4j$ ls -l scripts/
...  587 ... download.sh
...  219 ... environment.sh
...  215 ... move.sh
... 2919 ... settings.sh
...  248 ... unpack.sh
...  194 ... version.sh
```

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/OpenJDK17U-jre_x64_linux_hotspot_17.0.11_9.tar.gz](https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.11%2B9/OpenJDK17U-jre_x64_linux_hotspot_17.0.11_9.tar.gz)
Neo4j Enterprise Server | [install/neo4j-enterprise-5.20.0-unix.tar.gz](https://neo4j.com/artifact.php?name=neo4j-enterprise-5.20.0-unix.tar.gz)
GDS library | [install/neo4j-graph-data-science-2.6.7.zip](https://graphdatascience.ninja/neo4j-graph-data-science-2.6.7.zip)

The instructions below will use a simple script to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
<user>@<machine>:~/neo4j$ sh -x scripts/download.sh
<user>@<machine>:~/neo4j$ ls -l install/
... 374718725 ... neo4j-enterprise-5.20.0-unix.tar.gz
...  51828976 ... neo4j-graph-data-science-2.6.7.zip
...  46382823 ... OpenJDK17U-jre_x64_linux_hotspot_17.0.11_9.tar.gz
```

Do check that the sizes match with yours !

## Three - Unpacking the softwares

In this step, everything that is compressed will be unpacked. Typically that's the Neo4j software, the Java software and the Graph Data Science zip.

```
<user>@<machine>:~/neo4j$ sh -x scripts/unpack.sh
+ tar -xzf install/OpenJDK17U-jre_x64_linux_hotspot_17.0.11_9.tar.gz
+ tar -xzf install/neo4j-enterprise-5.20.0-unix.tar.gz
+ unzip -q install/neo4j-graph-data-science-2.6.7.zip -d install

<user>@<machine>:~/neo4j$ ls -l
... install
... jdk-17.0.11+9-jre
... neo4j-enterprise-5.20.0
... scripts
```

## Four - Move plugins in place
With all the plugins now in jar form, it's time to move them into the plugins folder.

```
<user>@<machine>:~/neo4j$ sh -x scripts/move.sh
+ mv neo4j-enterprise-5.20.0/labs/apoc-5.19.0-core.jar neo4j-enterprise-5.20.0/plugins
+ mv install/neo4j-graph-data-science-2.6.7.jar neo4j-enterprise-5.20.0/plugins
```
And verify that things match up ...
```
<user>@<machine>:~/neo4j$ ls -l neo4j-enterprise-5.20.0/plugins/
...  2887492 ... apoc-5.19.0-core.jar
... 58520078 ... neo4j-graph-data-science-2.6.7.jar
...     2217 ... README.txt
```

With that done, it’s time for some basic customization ...


## Five - Settings
Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below (that you downloaded earlier) fixes what needs fixing and also sets the initial password for the database to **morpheus**. Alternatively you can also modify the **neo4j.conf** and **apoc.conf** files manually, the statement shows all the changes you need to make.

```
<user>@<machine>:~/neo4j$ sh -x scripts/settings.sh
Changed password for user 'neo4j'. IMPORTANT: this change will only take effect if performed before the database is started for the first time.

<user>@<machine>:~/neo4j$ tail -n 23 neo4j-enterprise-5.20.0/conf/neo4j.conf
# Custom - Generic
server.config.strict_validation.enabled=false
# Custom - Metrics
server.metrics.enabled=true
server.metrics.filter=*
server.metrics.csv.enabled=false
server.metrics.prometheus.enabled=false
server.metrics.graphite.enabled=false
server.metrics.jmx.enabled=true
# Custom - Query Log
db.logs.query.enabled=OFF
# Custom - Miscellaneous
dbms.db.timezone=SYSTEM
dbms.security.procedures.unrestricted=apoc*,gds*
browser.remote_content_hostname_whitelist=*
# Custom - Memory
server.memory.heap.initial_size=2g
server.memory.heap.max_size=2g
server.memory.pagecache.size=1g
dbms.memory.transaction.total.max=2000m
db.memory.transaction.max=1g
# Custom - Network Settings
server.default_listen_address=0.0.0.0

<user>@<machine>:~/neo4j$ cat neo4j-enterprise-5.20.0/conf/apoc.conf
apoc.export.file.enabled=true
apoc.import.file.enabled=true
apoc.import.file.use_neo4j_config=true
```

Ready to start now ...

## Six - Starting
We are going to be running the database in console mode. That means that the command we are going to issue will continue running in the foreground (so do not close the shell unless you want to bring down the database). An important thing here is that you need to have the correct (17 for Neo4j 5.x.x) Java environment. And the final script you downloaded earlier does just that ...

```
<user>@<machine>:~/neo4j$ . ./scripts/environment.sh
<user>@<machine>:~/neo4j$ echo $JAVA_HOME
<yourlocation>/neo4j/jdk-17.0.11+9-jre
<user>@<machine>:~/neo4j$ neo4j-enterprise-5.20.0/bin/neo4j console
Directories in use:
home:         /home/<user>/neo4j-enterprise-5.20.0
config:       /home/<user>/neo4j-enterprise-5.20.0/conf
logs:         /home/<user>/neo4j-enterprise-5.20.0/logs
plugins:      /home/<user>/neo4j-enterprise-5.20.0/plugins
import:       /home/<user>/neo4j-enterprise-5.20.0/import
data:         /home/<user>/neo4j-enterprise-5.20.0/data
certificates: /home/<user>/neo4j-enterprise-5.20.0/certificates
licenses:     /home/<user>/neo4j-enterprise-5.20.0/licenses
run:          /home/<user>/neo4j-enterprise-5.20.0/run
Starting Neo4j.
2024-05-29 07:19:46.290+0000 INFO  Logging config in use: File '/home/<user>/neo4j-enterprise-5.20.0/conf/user-logs.xml'
2024-05-29 07:19:46.301+0000 INFO  The license agreement was accepted with environment variable NEO4J_ACCEPT_LICENSE_AGREEMENT=yes when the Software was started.


2024-05-29 07:19:46.353+0000 INFO  Starting...
2024-05-29 07:19:47.311+0000 INFO  Resolved endpoints with LIST{endpoints:'[localhost:5000]'} to '[localhost:5000]'
2024-05-29 07:19:48.117+0000 INFO  ======== Neo4j 5.20.0 ========
2024-05-29 07:19:48.135+0000 INFO  This instance is ServerId{xxxxxxxx} (xxxxxxxx-yyyy-zzzz-aaaa-bbbbbbbbbbbb)
2024-05-29 07:19:48.161+0000 INFO  Progress tracking: enabled
2024-05-29 07:19:48.162+0000 INFO  Memory usage guard: minimum estimate
2024-05-29 07:19:48.164+0000 INFO  GDS license file: null
2024-05-29 07:19:48.165+0000 INFO  GDS license state: unlicensed
2024-05-29 07:19:48.169+0000 INFO  Register GraphDataScience...
2024-05-29 07:19:48.180+0000 INFO  GraphDataScience registered.
2024-05-29 07:19:48.180+0000 INFO  Register GraphDataScienceExtras...
2024-05-29 07:19:48.180+0000 INFO  GraphDataScienceExtras registered.
2024-05-29 07:19:48.181+0000 INFO  Register MetricsFacade...
2024-05-29 07:19:48.181+0000 INFO  MetricsFacade registered.
2024-05-29 07:19:48.182+0000 INFO  Register legacy Task Store/ Registry...
2024-05-29 07:19:48.183+0000 INFO  Task Store/ Registry registered.
2024-05-29 07:19:48.183+0000 INFO  Register legacy User Log Registry...
2024-05-29 07:19:48.184+0000 INFO  User Log Registry registered.
2024-05-29 07:19:48.285+0000 INFO  GDS compatibility: for Neo4j Settings 5.x -- available, for Neo4j Settings 4.4 -- not available, selected: Neo4j Settings 5.x
2024-05-29 07:19:48.285+0000 INFO  GDS compatibility: for Neo4j 4.4 -- not available, for Neo4j 5.11 -- not available, for Neo4j 5.12 -- not available, for Neo4j 5.13 -- not available, for Neo4j 5.14 -- not available, for Neo4j 5.15 -- not available, for Neo4j 5.16 -- not available, for Neo4j 5.17 -- not available, for Neo4j 5.18 -- not available, for Neo4j 5.19 -- not available, for Neo4j 5.20 -- available, selected: Neo4j 5.20
2024-05-29 07:19:48.531+0000 INFO  Resolved endpoints with LIST{endpoints:'[localhost:5000]'} to '[localhost:5000]'
2024-05-29 07:19:50.294+0000 INFO  Default database 'neo4j' is created
2024-05-29 07:19:58.501+0000 INFO  Notify listeners for DB 'system' with new enrichment mode: OFF
2024-05-29 07:19:58.502+0000 INFO  Notify listeners for DB 'neo4j' with new enrichment mode: OFF
2024-05-29 07:19:58.536+0000 INFO  Anonymous Usage Data is being sent to Neo4j, see https://neo4j.com/docs/usage_data/
2024-05-29 07:19:58.542+0000 INFO  Bolt enabled on 0.0.0.0:7687.
2024-05-29 07:19:58.545+0000 INFO  Bolt (Routing) enabled on 0.0.0.0:7688.
2024-05-29 07:19:58.573+0000 INFO  Notify listeners for DB 'neo4j' with new enrichment mode: OFF
2024-05-29 07:19:58.616+0000 INFO  Notify listeners for DB 'neo4j' with new enrichment mode: OFF
2024-05-29 07:19:58.618+0000 INFO  Notify listeners for DB 'neo4j' with new enrichment mode: OFF
2024-05-29 07:19:59.173+0000 INFO  HTTP enabled on 0.0.0.0:7474.
2024-05-29 07:19:59.174+0000 INFO  Remote interface available at http://localhost:7474/
2024-05-29 07:19:59.177+0000 INFO  id: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
2024-05-29 07:19:59.177+0000 INFO  name: system
2024-05-29 07:19:59.177+0000 INFO  creationDate: 2024-05-29T09:19:49.529+02:00
2024-05-29 07:19:59.177+0000 INFO  Started.
```

Don't worry about the following (possible) issues:

--> An ulimit **WARNING**. That's a production concern, not something to worry about for this setup.

**Enjoy!**

## Appendix - Just the commands

The observation has been made that it can be hard to correctly cut-and-paste the commands from in between the output and the explanation. Below you'll therefore find just the necessary commands.

**Setup**

The assumption is that you have positioned yourself in the location where the self-contained setup needs to go

```
mkdir neo4j
mkdir neo4j/scripts
cd neo4j
wget -O "scripts/version.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/version.sh
wget -O "scripts/download.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/download.sh
wget -O "scripts/unpack.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/unpack.sh
wget -O "scripts/move.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/move.sh
wget -O "scripts/settings.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/settings.sh
wget -O "scripts/environment.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/linux/environment.sh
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
neo4j-enterprise-5.20.0/bin/neo4j console
```
