**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **4.4.3**

**Last Update**: 2022/01/19 - Neo4j 4.4.3, GDS 1.8.2, APOC 4.4.0.2, Zulu 11.0.14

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
... 2058 ... download.sh
...  189 ... environment.sh
...  849 ... move.sh
... 2055 ... settings.sh
...  239 ... unpack.sh
...  141 ... version.sh
```

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/zulu11.54.23-ca-jre11.0.14-macosx_x64.zip](https://cdn.azul.com/zulu/bin/zulu11.54.23-ca-jre11.0.14-macosx_x64.zip)
Neo4j Enterprise Server | [install/neo4j-enterprise-4.4.3-unix.tar.gz](https://neo4j.com/artifact.php?name=neo4j-enterprise-4.4.3-unix.tar.gz)
APOC library | [install/apoc-4.4.0.2-all.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.4.0.2/apoc-4.4.0.2-all.jar)
APOC Couchbase dependencies | [install/apoc-couchbase-dependencies-4.4.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.4.0.2/apoc-couchbase-dependencies-4.4.0.2.jar)
APOC Email dependencies | [install/apoc-email-dependencies-4.4.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.4.0.2/apoc-email-dependencies-4.4.0.2.jar)
APOC MongoDB dependencies | [install/apoc-mongodb-dependencies-4.4.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.4.0.2/apoc-mongodb-dependencies-4.4.0.2.jar)
APOC NLP dependencies | [install/apoc-nlp-dependencies-4.4.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.4.0.2/apoc-nlp-dependencies-4.4.0.2.jar)
APOC XLS dependencies | [install/apoc-xls-dependencies-4.4.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.4.0.2/apoc-xls-dependencies-4.4.0.2.jar)
GDS library | [install/neo4j-graph-data-science-1.8.2-standalone.zip](https://s3-eu-west-1.amazonaws.com/com.neo4j.graphalgorithms.dist/graph-data-science/neo4j-graph-data-science-1.8.2-standalone.zip)

The instructions below will use a simple script to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
<machine>:neo4j <user>$ sh -x scripts/download.sh
<machine>:neo4j <user>$ ls -l install/
...   23304176 ... apoc-4.4.0.2-all.jar
...   13429472 ... apoc-couchbase-dependencies-4.4.0.2.jar
...     709134 ... apoc-email-dependencies-4.4.0.2.jar
...    1483696 ... apoc-mongodb-dependencies-4.4.0.2.jar
...   10848419 ... apoc-nlp-dependencies-4.4.0.2.jar
...   13956780 ... apoc-xls-dependencies-4.4.0.2.jar
...  206075615 ... neo4j-enterprise-4.4.3-unix.tar.gz
...   32329277 ... neo4j-graph-data-science-1.8.2-standalone.zip
...   39483382 ... zulu11.54.23-ca-jre11.0.14-macosx_x64.zip
```

Do check that the sizes match with yours !

## Three - Unpacking the softwares

In this step, everything that is compressed will be unpacked. Typically that's the Neo4j software, the Java software and the Graph Data Science zip.

```
<machine>:neo4j <user>$ sh -x scripts/unpack.sh
+ unzip -q install/zulu11.54.23-ca-jre11.0.14-macosx_x64.zip
+ tar -xzf install/neo4j-enterprise-4.4.3-unix.tar.gz
+ unzip -q install/neo4j-graph-data-science-1.8.2-standalone.zip -d install

<machine>:neo4j <user>$ ls -l
... install
... neo4j-enterprise-4.4.3
... scripts
... zulu11.54.23-ca-jre11.0.14-macosx_x64
```

## Four - Move plugins in place
With all the plugins now in jar form, it's time to move them into the plugins folder.

```
<machine>:neo4j <user>$ sh -x scripts/move.sh
+ mv install/apoc-4.4.0.2-all.jar neo4j-enterprise-4.4.3/plugins
+ mv install/apoc-couchbase-dependencies-4.4.0.2.jar neo4j-enterprise-4.4.3/plugins
+ mv install/apoc-email-dependencies-4.4.0.2.jar neo4j-enterprise-4.4.3/plugins
+ mv install/apoc-mongodb-dependencies-4.4.0.2.jar neo4j-enterprise-4.4.3/plugins
+ mv install/apoc-nlp-dependencies-4.4.0.2.jar neo4j-enterprise-4.4.3/plugins
+ mv install/apoc-xls-dependencies-4.4.0.2.jar neo4j-enterprise-4.4.3/plugins
+ mv install/neo4j-graph-data-science-1.8.2.jar neo4j-enterprise-4.4.3/plugins
```
And verify that things match up ...
```
<machine>:neo4j <user>$ ls -l neo4j-enterprise-4.4.3/plugins/
...      2217 ... README.txt
...  23304176 ... apoc-4.4.0.2-all.jar
...  13429472 ... apoc-couchbase-dependencies-4.4.0.2.jar
...    709134 ... apoc-email-dependencies-4.4.0.2.jar
...   1483696 ... apoc-mongodb-dependencies-4.4.0.2.jar
...  10848419 ... apoc-nlp-dependencies-4.4.0.2.jar
...  13956780 ... apoc-xls-dependencies-4.4.0.2.jar
...  36446758 ... neo4j-graph-data-science-1.8.2.jar
```

With that done, it’s time for some basic customization ...

## Five - Settings
Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below (that you downloaded earlier) fixes what needs fixing and also sets the initial password for the database to **trinity**. Alternatively you can also modify the **neo4j.conf** and **apoc.conf** files manually, the statement shows all the changes you need to make.

```
<machine>:neo4j <user>$ sh -x scripts/settings.sh
Selecting JVM - Version:11.0.14+9-LTS, Name:OpenJDK 64-Bit Server VM, Vendor:Azul Systems, Inc.
Changed password for user 'neo4j'.

<machine>:neo4j <user>$ tail -n 16 neo4j-enterprise-4.4.3/conf/neo4j.conf
metrics.enabled=true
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
#dbms.logs.user.stdout_enabled=false
browser.remote_content_hostname_whitelist=*

<machine>:neo4j <user>$ cat neo4j-enterprise-4.4.3/conf/apoc.conf 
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
<yourlocation>/neo4j/zulu11.54.23-ca-jre11.0.14-macosx_x64
<machine>:neo4j <user>$ neo4j-enterprise-4.4.3/bin/neo4j console
Directories in use:
home:         /Users/<user>/neo4j/neo4j-enterprise-4.4.3
config:       /Users/<user>/neo4j/neo4j-enterprise-4.4.3/conf
logs:         /Users/<user>/neo4j/neo4j-enterprise-4.4.3/logs
plugins:      /Users/<user>/neo4j/neo4j-enterprise-4.4.3/plugins
import:       /Users/<user>/neo4j/neo4j-enterprise-4.4.3/import
data:         /Users/<user>/neo4j/neo4j-enterprise-4.4.3/data
certificates: /Users/<user>/neo4j/neo4j-enterprise-4.4.3/certificates
licenses:     /Users/<user>/neo4j/neo4j-enterprise-4.4.3/licenses
run:          /Users/<user>/neo4j/neo4j-enterprise-4.4.3/run
Starting Neo4j.
2022-01-20 09:48:58.545+0100 INFO  Starting...
2022-01-20 09:48:59.422+0100 INFO  This instance is ServerId{xxxxxxxx} (xxxxxxxx-yyyy-zzzz-aaaa-bbbbbbbbbbbb)
2022-01-20 09:49:02.648+0100 INFO  ======== Neo4j 4.4.3 ========
2022-01-20 09:49:49.676+0100 INFO  Called db.clearQueryCaches(): Query cache already empty.
2022-01-20 09:49:50.584+0100 INFO  Bolt enabled on [0:0:0:0:0:0:0:0]:7687.
2022-01-20 09:49:52.513+0100 INFO  Remote interface available at http://localhost:7474/
2022-01-20 09:49:52.520+0100 INFO  id: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
2022-01-20 09:49:52.521+0100 INFO  name: system
2022-01-20 09:49:52.521+0100 INFO  creationDate: 2022-01-20T09:49:04.584+01:00
2022-01-20 09:49:52.521+0100 INFO  Started.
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
neo4j-enterprise-4.4.3/bin/neo4j console
```
