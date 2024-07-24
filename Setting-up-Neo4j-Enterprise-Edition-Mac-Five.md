**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **5.21.2**

**Last Update**: 2024/07/24 - Neo4j 5.21.2, Java 17.0.12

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
* [version.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/version.sh)
* [download.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/download.sh)
* [unpack.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/unpack.sh)
* [move.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/move.sh)
* [settings.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/settings.sh)
* [environment.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/environment.sh)

```
<machine>:neo4j <user>$ curl -o "scripts/version.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/version.sh
<machine>:neo4j <user>$ curl -o "scripts/download.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/download.sh
<machine>:neo4j <user>$ curl -o "scripts/unpack.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/unpack.sh
<machine>:neo4j <user>$ curl -o "scripts/move.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/move.sh
<machine>:neo4j <user>$ curl -o "scripts/settings.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/settings.sh
<machine>:neo4j <user>$ curl -o "scripts/environment.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/environment.sh
```
Do verify the sizes match up ...
```
<machine>:neo4j <user>$ ls -l scripts/
...  592 ... download.sh
...  233 ... environment.sh
...  215 ... move.sh
... 3118 ... settings.sh
...  246 ... unpack.sh
...  194 ... version.sh
```

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/OpenJDK17U-jre_x64_mac_hotspot_17.0.12_7.tar.gz](https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.12%2B7/OpenJDK17U-jre_x64_mac_hotspot_17.0.12_7.tar.gz)
Neo4j Enterprise Server | [install/neo4j-enterprise-5.21.2-unix.tar.gz](https://neo4j.com/artifact.php?name=neo4j-enterprise-5.21.2-unix.tar.gz)
GDS library | [install/neo4j-graph-data-science-2.7.0.zip](https://graphdatascience.ninja/neo4j-graph-data-science-2.7.0.zip)

The instructions below will use a simple script to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
<machine>:neo4j <user>$ sh -x scripts/download.sh
<machine>:neo4j <user>$ ls -l install/
...   37832895 ... OpenJDK17U-jre_x64_mac_hotspot_17.0.12_7.tar.gz
...  409652201 ... neo4j-enterprise-5.21.2-unix.tar.gz
...   51647151 ... neo4j-graph-data-science-2.7.0.zip
```

Do check that the sizes match with yours !

## Three - Unpacking the softwares

In this step, everything that is compressed will be unpacked. Typically that's the Neo4j software, the Java software and the Graph Data Science zip.

```
<machine>:neo4j <user>$ sh -x scripts/unpack.sh
+ tar -xzf install/OpenJDK17U-jre_x64_mac_hotspot_17.0.12_7.tar.gz
+ tar -xzf install/neo4j-enterprise-5.21.2-unix.tar.gz
+ unzip -q install/neo4j-graph-data-science-2.7.0.zip -d install

<machine>:neo4j <user>$ ls -l
... install
... jdk-17.0.12+7-jre
... neo4j-enterprise-5.21.2
... scripts
```

## Four - Move plugins in place
With all the plugins now in jar form, it's time to move them into the plugins folder.

```
<machine>:neo4j <user>$ sh -x scripts/move.sh
+ mv neo4j-enterprise-5.21.2/labs/apoc-5.21.2-core.jar neo4j-enterprise-5.21.2/plugins
+ mv install/neo4j-graph-data-science-2.7.0.jar neo4j-enterprise-5.21.2/plugins
```
And verify that things match up ...
```
<machine>:neo4j <user>$ ls -l neo4j-enterprise-5.21.2/plugins/
...      2217 ... README.txt
...   2888126 ... apoc-core-5.21.2-core.jar
...  58324713 ... neo4j-graph-data-science-2.7.0.jar
```

With that done, it’s time for some basic customization ...

## Five - Settings
Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below (that you downloaded earlier) fixes what needs fixing and also sets the initial password for the database to **morpheus**. Alternatively you can also modify the **neo4j.conf** and **apoc.conf** files manually, the statement shows all the changes you need to make.

```
<machine>:neo4j <user>$ sh -x scripts/settings.sh
Changed password for user 'neo4j'. IMPORTANT: this change will only take effect if performed before the database is started for the first time.

<machine>:neo4j <user>$ tail -n 25 neo4j-enterprise-5.21.2/conf/neo4j.conf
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
# no usage data collection please
dbms.usage_report.enabled=false

<machine>:neo4j <user>$ cat neo4j-enterprise-5.21.2/conf/apoc.conf 
apoc.export.file.enabled=true
apoc.import.file.enabled=true
apoc.import.file.use_neo4j_config=true
```

Ready to start now ...

## Six - Starting
We are going to be running the database in console mode. That means that the command we are going to issue will continue running in the foreground (so do not close the Terminal app unless you want to bring down the database). An important thing here is that you need to have the correct (17 for Neo4j 5.x.x) Java environment. And the final script you downloaded earlier does just that ...

```
<machine>:neo4j <user>$ . ./scripts/environment.sh
<machine>:neo4j <user>$ echo $JAVA_HOME
<yourlocation>/neo4j/jdk-17.0.12+7-jre/Contents/Home
<machine>:neo4j <user>$ neo4j-enterprise-5.21.2/bin/neo4j console
Directories in use:
home:         <yourlocation>/neo4j/neo4j-enterprise-5.21.2
config:       <yourlocation>/neo4j/neo4j-enterprise-5.21.2/conf
logs:         <yourlocation>/neo4j/neo4j-enterprise-5.21.2/logs
plugins:      <yourlocation>/neo4j/neo4j-enterprise-5.21.2/plugins
import:       <yourlocation>/neo4j/neo4j-enterprise-5.21.2/import
data:         <yourlocation>/neo4j/neo4j-enterprise-5.21.2/data
certificates: <yourlocation>/neo4j/neo4j-enterprise-5.21.2/certificates
licenses:     <yourlocation>/neo4j/neo4j-enterprise-5.21.2/licenses
run:          <yourlocation>/neo4j/neo4j-enterprise-5.21.2/run
Starting Neo4j.
2024-07-24 05:34:29.270+0000 INFO  Logging config in use: File '<yourlocation>/neo4j/neo4j-enterprise-5.21.2/conf/user-logs.xml'
2024-07-24 05:34:29.289+0000 INFO  The license agreement was accepted with environment variable NEO4J_ACCEPT_LICENSE_AGREEMENT=yes when the Software was started.


2024-07-24 05:34:29.331+0000 INFO  Starting...
2024-07-24 05:34:32.342+0000 INFO  ======== Neo4j 5.21.2 ========
2024-07-24 05:34:32.374+0000 INFO  This instance is ServerId{xxxxxxxx} (xxxxxxxx-yyyy-zzzz-aaaa-bbbbbbbbbbbb)
2024-07-24 05:34:32.429+0000 INFO  GDS license file: null
2024-07-24 05:34:32.429+0000 INFO  GDS license state: unlicensed
2024-07-24 05:34:32.431+0000 INFO  Prometheus: disabled
2024-07-24 05:34:32.432+0000 INFO  Server metrics filter: [*]
2024-07-24 05:34:32.436+0000 INFO  Progress tracking: enabled
2024-07-24 05:34:32.436+0000 INFO  Memory usage guard: minimum estimate
2024-07-24 05:34:32.440+0000 INFO  Building Graph Data Science extension...
2024-07-24 05:34:32.445+0000 INFO  Register Graph Data Science...
2024-07-24 05:34:32.445+0000 INFO  Graph Data Science registered.
2024-07-24 05:34:32.446+0000 INFO  Register Metrics Facade...
2024-07-24 05:34:32.446+0000 INFO  Metrics Facade registered.
2024-07-24 05:34:32.447+0000 INFO  Register Model Catalog...
2024-07-24 05:34:32.447+0000 INFO  Model Catalog registered.
2024-07-24 05:34:32.447+0000 INFO  Register Task Registry Factory...
2024-07-24 05:34:32.448+0000 INFO  Task Registry Factory registered.
2024-07-24 05:34:32.448+0000 INFO  Register Task Store...
2024-07-24 05:34:32.449+0000 INFO  Task Store registered.
2024-07-24 05:34:32.449+0000 INFO  Register User Log Registry Factory...
2024-07-24 05:34:32.449+0000 INFO  User Log Registry Factory registered.
2024-07-24 05:34:32.450+0000 INFO  Graph Data Science extension built.
2024-07-24 05:34:32.450+0000 INFO  Building Graph Data Science Extras extension...
2024-07-24 05:34:32.450+0000 INFO  Register Graph Data Science Extras...
2024-07-24 05:34:32.451+0000 INFO  Graph Data Science Extras registered.
2024-07-24 05:34:32.451+0000 INFO  Graph Data Science Extras extension built.
2024-07-24 05:34:32.733+0000 INFO  GDS compatibility: for Neo4j 5.15 -- not available, for Neo4j 5.16 -- not available, for Neo4j 5.17 -- not available, for Neo4j 5.18 -- not available, for Neo4j 5.19 -- not available, for Neo4j 5.20 -- not available, for Neo4j 5.21 -- available, selected: Neo4j 5.21
2024-07-24 05:34:32.926+0000 INFO  Resolved endpoints with LIST{endpoints:'[localhost:5000]'} to '[localhost:5000]'
2024-07-24 05:34:33.980+0000 INFO  Resolved endpoints with LIST{endpoints:'[localhost:5000]'} to '[localhost:5000]'
2024-07-24 05:34:35.746+0000 INFO  Default database 'neo4j' is created
2024-07-24 05:34:49.652+0000 INFO  Bolt enabled on 0.0.0.0:7687.
2024-07-24 05:34:49.654+0000 INFO  Bolt (Routing) enabled on 0.0.0.0:7688.
2024-07-24 05:34:50.551+0000 INFO  HTTP enabled on 0.0.0.0:7474.
2024-07-24 05:34:50.552+0000 INFO  Remote interface available at http://localhost:7474/
2024-07-24 05:34:50.556+0000 INFO  id: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
2024-07-24 05:34:50.557+0000 INFO  name: system
2024-07-24 05:34:50.557+0000 INFO  creationDate: 2024-07-24T07:34:34.675+02:00
2024-07-24 05:34:50.557+0000 INFO  Started.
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
curl -o "scripts/version.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/version.sh
curl -o "scripts/download.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/download.sh
curl -o "scripts/unpack.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/unpack.sh
curl -o "scripts/move.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/move.sh
curl -o "scripts/settings.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/settings.sh
curl -o "scripts/environment.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/mac/environment.sh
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
neo4j-enterprise-5.21.2/bin/neo4j console
```
