**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **4.1.1**

**Last Update**: 2020/08/24 - GDS update

**Important** : All of the below is executed in the Terminal app !

## One - Location Location Location

This document will assume everything (software, installation, database) is going to happen in a single **neo4j** folder (which is created below). This folder must reside in a location that is writable for the user with which you are logged on. No elevated rights will be needed (and try to avoid using root). The **/Users/<your user>** folder is perfect.
```
<user>@<machine>:~$
<user>@<machine>:~$ mkdir neo4j
<user>@<machine>:~$ mkdir neo4j/scripts
<user>@<machine>:~$ cd neo4j
<user>@<machine>:~/neo4j$
```

Everything that follows will assume that you are positioned in the neo4j folder !

Now, five scripts need to be put in the scripts folder. You can download these from here :
* [version.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/version.sh)
* [download.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/download.sh)
* [unpack.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/unpack.sh)
* [settings.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/settings.sh)
* [environment.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/environment.sh)

```
<user>@<machine>:~/neo4j$ curl -o "scripts/version.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/version.sh
<user>@<machine>:~/neo4j$ curl -o "scripts/download.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/download.sh
<user>@<machine>:~/neo4j$ curl -o "scripts/unpack.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/unpack.sh
<user>@<machine>:~/neo4j$ curl -o "scripts/settings.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/settings.sh
<user>@<machine>:~/neo4j$ curl -o "scripts/environment.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/environment.sh
```
Do verify the sizes match up ...
```
<user>@<machine>:~/neo4j$ ls -l scripts/
... 1115 ... download.sh
...  131 ... environment.sh
... 1223 ... settings.sh
...  616 ... unpack.sh
...  140 ... version.sh
```

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/zulu11.41.23-ca-jre11.0.8-macosx_x64.zip](https://cdn.azul.com/zulu/bin/zulu11.41.23-ca-jre11.0.8-macosx_x64.zip)
Neo4j Enterprise Server | [install/neo4j-enterprise-4.1.1-unix.tar.gz](https://neo4j.com/artifact.php?name=neo4j-enterprise-4.1.1-unix.tar.gz)
APOC library | [install/apoc-4.1.0.2-all.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.1.0.2/apoc-4.1.0.2-all.jar)
APOC NLP dependencies | [install/apoc-nlp-dependencies-4.1.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.1.0.2/apoc-nlp-dependencies-4.1.0.2.jar)
APOC MongoDB dependencies | [install/apoc-mongodb-dependencies-4.1.0.2.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.1.0.2/apoc-mongodb-dependencies-4.1.0.2.jar)
GDS library | [install/neo4j-graph-data-science-1.3.2-standalone.zip](https://s3-eu-west-1.amazonaws.com/com.neo4j.graphalgorithms.dist/graph-data-science/neo4j-graph-data-science-1.3.2-standalone.zip)

The instructions below will use a simple script to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
<user>@<machine>:~/neo4j$ sh -x scripts/download.sh
<user>@<machine>:~/neo4j$ ls -l install/
...  18509757 ... apoc-4.1.0.2-all.jar
...   1483695 ... apoc-mongodb-dependencies-4.1.0.2.jar
...  10848418 ... apoc-nlp-dependencies-4.1.0.2.jar
... 149301066 ... neo4j-enterprise-4.1.1-unix.tar.gz
...   6703881 ... neo4j-graph-data-science-1.3.2-standalone.zip
...  39365603 ... zulu11.41.23-ca-jre11.0.8-macosx_x64.zip
```

Do check that the sizes match with yours !

## Three - Unpacking the softwares

In this step both the java and and the neo4j softwares are unpacked and the apoc jar file is put in the correct location. As in the previous step a small script (that you downloaded earlier) will be used to do that.

```
<user>@<machine>:~/neo4j$ sh -x scripts/unpack.sh
+ unzip -q install/zulu11.41.23-ca-jre11.0.8-macosx_x64.zip
+ tar -xzf install/neo4j-enterprise-4.1.1-unix.tar.gz
+ unzip -q install/neo4j-graph-data-science-1.3.2-standalone.zip -d install
+ mv install/apoc-4.1.0.2-all.jar neo4j-enterprise-4.1.1/plugins
+ mv install/apoc-mongodb-dependencies-4.1.0.2.jar neo4j-enterprise-4.1.1/plugins
+ mv install/apoc-nlp-dependencies-4.1.0.2.jar neo4j-enterprise-4.1.1/plugins
+ mv install/neo4j-graph-data-science-1.3.2-standalone.jar neo4j-enterprise-4.1.1/plugins

<user>@<machine>:~/neo4j$ ls -l
... install
... neo4j-enterprise-4.1.1
... scripts
... zulu11.41.23-ca-jre11.0.8-macosx_x64

<user>@<machine>:~/neo4j$ ls -l neo4j-enterprise-4.1.1/plugins/
... 18509757 ... apoc-4.1.0.2-all.jar
...  1483695 ... apoc-mongodb-dependencies-4.1.0.2.jar
... 10848418 ... apoc-nlp-dependencies-4.1.0.2.jar
...  7348466 ... neo4j-graph-data-science-1.3.2-standalone.jar
...     2217 ... README.txt
```

With that done, it’s time for some basic customization ...

## Four - Settings
Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below (that you downloaded earlier) fixes what needs fixing and also sets the initial password for the database to **trinity**. Alternatively you can also modify the **neo4j.conf** and **apoc.conf** files manually, the statement shows all the changes you need to make.

```
<user>@<machine>:~/neo4j$ sh -x scripts/settings.sh
WARNING: Max 1024 open files allowed, minimum of 40000 recommended. See the Neo4j manual.
Changed password for user 'neo4j'.

<user>@<machine>:~/neo4j$ cat neo4j-enterprise-4.1.1/conf/neo4j.conf | tail -n 8
metrics.enabled=false
dbms.security.procedures.unrestricted=apoc.*,gds.*
dbms.default_listen_address=0.0.0.0
dbms.logs.query.enabled=off
dbms.memory.heap.initial_size=2048m
dbms.memory.heap.max_size=2048m
dbms.memory.pagecache.size=1g
dbms.tx_log.rotation.retention_policy=1G size

<user>@<machine>:~/neo4j$ cat neo4j-enterprise-4.1.1/conf/apoc.conf 
apoc.export.file.enabled=true
apoc.import.file.enabled=true
```

You can safely ignore that WARNING (if you get it) for now. That does matter for production, it doesn’t matter here.

Ready to start now ...

## Five - Starting
We are going to be running the database in console mode. That means that the command we are going to issue will continue running in the foreground (so do not close the shell unless you want to bring down the database). An important thing here is that you need to have the correct (11 for Neo4j 4.x.x) Java environment. And the final script you downloaded earlier does just that ...

```
<user>@<machine>:~/neo4j$ . ./scripts/environment.sh
<user>@<machine>:~/neo4j$ echo $JAVA_HOME
<yourlocation>/neo4j/zulu11.41.23-ca-jre11.0.8-macosx_x64
<user>@<machine>:~/neo4j$ neo4j-enterprise-4.1.1/bin/neo4j console
Starting Neo4j.
WARNING: Max 1024 open files allowed, minimum of 40000 recommended. See the Neo4j manual.
APOC couln't set a URLStreamHandlerFactory since some other tool already did this (e.g. tomcat). This means you cannot use s3:// or hdfs:// style URLs in APOC. This is caused by a limitation of the JVM which we cannot fix. 
2020-08-25 06:26:21.517+0000 INFO  Starting...
2020-08-25 06:26:26.012+0000 INFO  ======== Neo4j 4.1.1 ========
2020-08-25 06:26:45.558+0000 INFO  Called db.clearQueryCaches(): Query cache already empty.
2020-08-25 06:26:45.970+0000 INFO  Bolt enabled on 0.0.0.0:7687.
2020-08-25 06:26:47.662+0000 INFO  Remote interface available at http://localhost:7474/
2020-08-25 06:26:47.663+0000 INFO  Started.
```

Yes, that's quite an ugly message from APOC there. It's a known 4.1.x issue and it's being worked on. You can ignore it for the time being, all relevant functionality does work.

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
curl -o "scripts/settings.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/settings.sh
curl -o "scripts/environment.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/environment.sh
```

**Installation**

The assumption is that you have positioned yourself in the **neo4j** folder (created in **Setup**)
```
sh -x scripts/download.sh
sh -x scripts/unpack.sh
sh -x scripts/settings.sh
```

**Running**

Whereas **Setup** and **Installation** are only executed once, this one is repeated every time you want to start the database. The assumption is that you have positioned yourself in the **neo4j** folder (created in **Setup**)

```
. ./scripts/environment.sh
neo4j-enterprise-4.1.1/bin/neo4j console
```
