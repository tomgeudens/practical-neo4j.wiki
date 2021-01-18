**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **4.2.2**

**Last Update**: 2021/01/11 - Neo4j Server 4.2.2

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
... 1115 ... download.sh
...  189 ... environment.sh
...  400 ... move.sh
... 1670 ... settings.sh
...  239 ... unpack.sh
...  142 ... version.sh
```

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/zulu11.43.55-ca-jre11.0.9.1-macosx_x64.zip](https://cdn.azul.com/zulu/bin/zulu11.43.55-ca-jre11.0.9.1-macosx_x64.zip)
Neo4j Enterprise Server | [install/neo4j-enterprise-4.2.2-unix.tar.gz](https://neo4j.com/artifact.php?name=neo4j-enterprise-4.2.2-unix.tar.gz)
APOC library | [install/apoc-4.2.0.0-all.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.2.0.0/apoc-4.2.0.0-all.jar)
APOC NLP dependencies | [install/apoc-nlp-dependencies-4.2.0.0.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.2.0.0/apoc-nlp-dependencies-4.2.0.0.jar)
APOC MongoDB dependencies | [install/apoc-mongodb-dependencies-4.2.0.0.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.2.0.0/apoc-mongodb-dependencies-4.2.0.0.jar)
GDS library | [install/neo4j-graph-data-science-1.4.1-standalone.zip](https://s3-eu-west-1.amazonaws.com/com.neo4j.graphalgorithms.dist/graph-data-science/neo4j-graph-data-science-1.4.1-standalone.zip)

The instructions below will use a simple script to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
<machine>:neo4j <user>$ sh -x scripts/download.sh
<machine>:neo4j <user>$ ls -l install/
...  18503746 ... apoc-4.2.0.0-all.jar
...   1483694 ... apoc-mongodb-dependencies-4.2.0.0.jar
...  10848417 ... apoc-nlp-dependencies-4.2.0.0.jar
... 146681571 ... neo4j-enterprise-4.2.2-unix.tar.gz
...   9134784 ... neo4j-graph-data-science-1.4.1-standalone.zip
...  39716217 ... zulu11.43.55-ca-jre11.0.9.1-macosx_x64.zip
```

Do check that the sizes match with yours !

## Three - Unpacking the softwares

In this step, everything that is compressed will be unpacked. Typically that's the Neo4j software, the Java software and the Graph Data Science zip.

```
<machine>:neo4j <user>$ sh -x scripts/unpack.sh
+ unzip -q install/zulu11.43.55-ca-jre11.0.9.1-macosx_x64.zip
+ tar -xzf install/neo4j-enterprise-4.2.2-unix.tar.gz
+ unzip -q install/neo4j-graph-data-science-1.4.1-standalone.zip -d install

<machine>:neo4j <user>$ ls -l
... install
... neo4j-enterprise-4.2.2
... scripts
... zulu11.43.55-ca-jre11.0.9.1-macosx_x64
```

## Four - Move plugins in place
With all the plugins now in jar form, it's time to move them into the plugins folder.

```
<machine>:neo4j <user>$ sh -x scripts/move.sh
+ mv install/apoc-4.2.0.0-all.jar neo4j-enterprise-4.2.2/plugins
+ mv install/apoc-mongodb-dependencies-4.2.0.0.jar neo4j-enterprise-4.2.2/plugins
+ mv install/apoc-nlp-dependencies-4.2.0.0.jar neo4j-enterprise-4.2.2/plugins
+ mv install/neo4j-graph-data-science-1.4.1-standalone.jar neo4j-enterprise-4.2.2/plugins
```
And verify that things match up ...
```
<machine>:neo4j <user>$ ls -l neo4j-enterprise-4.2.2/plugins/
...      2217 ... README.txt
...  18503746 ... apoc-4.2.0.0-all.jar
...   1483694 ... apoc-mongodb-dependencies-4.2.0.0.jar
...  10848417 ... apoc-nlp-dependencies-4.2.0.0.jar
...   9984132 ... neo4j-graph-data-science-1.4.1-standalone.jar
```

With that done, it’s time for some basic customization ...

## Five - Settings
Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below (that you downloaded earlier) fixes what needs fixing and also sets the initial password for the database to **trinity**. Alternatively you can also modify the **neo4j.conf** and **apoc.conf** files manually, the statement shows all the changes you need to make.

```
<machine>:neo4j <user>$ sh -x scripts/settings.sh
Changed password for user 'neo4j'.

<machine>:neo4j <user>$ tail -n 13 neo4j-enterprise-4.2.2/conf/neo4j.conf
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
dbms.tx_log.rotation.retention_policy=1G size
browser.remote_content_hostname_whitelist=*

<machine>:neo4j <user>$ cat neo4j-enterprise-4.2.2/conf/apoc.conf 
apoc.export.file.enabled=true
apoc.import.file.enabled=true
```

Ready to start now ...

## Six - Starting
We are going to be running the database in console mode. That means that the command we are going to issue will continue running in the foreground (so do not close the Terminal app unless you want to bring down the database). An important thing here is that you need to have the correct (11 for Neo4j 4.x.x) Java environment. And the final script you downloaded earlier does just that ...

```
<machine>:neo4j <user>$ . ./scripts/environment.sh
<machine>:neo4j <user>$ echo $JAVA_HOME
<yourlocation>/neo4j/zulu11.43.55-ca-jre11.0.9.1-macosx_x64
<machine>:neo4j <user>$ neo4j-enterprise-4.2.2/bin/neo4j console
Starting Neo4j.
2021-01-11 06:08:47.999+0000 INFO  Starting...
2021-01-11 06:08:53.262+0000 INFO  ======== Neo4j 4.2.2 ========
2021-01-11 06:09:22.760+0000 INFO  Called db.clearQueryCaches(): Query cache already empty.
2021-01-11 06:09:23.393+0000 INFO  Bolt enabled on 0.0.0.0:7687.
2021-01-11 06:09:25.497+0000 INFO  Remote interface available at http://localhost:7474/
2021-01-11 06:09:25.498+0000 INFO  Started.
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
neo4j-enterprise-4.2.2/bin/neo4j console
```
