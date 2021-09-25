**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user single machine developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **4.3.4**

**Last Update**: 2021/09/25 - Neo4j 4.3.4, APOC 4.3.0.2, GDS 1.7.0

**BUG**: There's currently a pending issue with the APOC 4.3.0.2 redis dependency on Linux. Remove that jar from the plugins folder before starting the database.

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
... 2028 ... download.sh
...  188 ... environment.sh
...  848 ... move.sh
... 1875 ... settings.sh
...  241 ... unpack.sh
...  141 ... version.sh
```

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/zulu11.50.19-ca-jre11.0.12-linux_x64.tar.gz](https://cdn.azul.com/zulu/bin/zulu11.50.19-ca-jre11.0.12-linux_x64.tar.gz)
Neo4j Enterprise Server | [install/neo4j-enterprise-4.3.4-unix.tar.gz](https://neo4j.com/artifact.php?name=neo4j-enterprise-4.3.4-unix.tar.gz)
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
<user>@<machine>:~/neo4j$ sh -x scripts/download.sh
<user>@<machine>:~/neo4j$ ls -l install/
...  23553822 ... apoc-4.3.0.2-all.jar
...  13429472 ... apoc-couchbase-dependencies-4.3.0.2.jar
...    709134 ... apoc-email-dependencies-4.3.0.2.jar
...   1483696 ... apoc-mongodb-dependencies-4.3.0.2.jar
...  10848419 ... apoc-nlp-dependencies-4.3.0.2.jar
...   5623391 ... apoc-redis-dependencies-4.3.0.2.jar
...  13956780 ... apoc-xls-dependencies-4.3.0.2.jar
... 156765600 ... neo4j-enterprise-4.3.4-unix.tar.gz
...  34279129 ... neo4j-graph-data-science-1.7.0-standalone.zip
...  43875763 ... zulu11.50.19-ca-jre11.0.12-linux_x64.tar.gz

```

Do check that the sizes match with yours !

## Three - Unpacking the softwares

In this step, everything that is compressed will be unpacked. Typically that's the Neo4j software, the Java software and the Graph Data Science zip.

```
<user>@<machine>:~/neo4j$ sh -x scripts/unpack.sh
+ tar -xzf install/zulu11.50.19-ca-jre11.0.12-linux_x64.tar.gz
+ tar -xzf install/neo4j-enterprise-4.3.4-unix.tar.gz
+ unzip -q install/neo4j-graph-data-science-1.7.0-standalone.zip -d install

<user>@<machine>:~/neo4j$ ls -l
... install
... neo4j-enterprise-4.3.4
... scripts
... zulu11.50.19-ca-jre11.0.12-linux_x64
```

## Four - Move plugins in place
With all the plugins now in jar form, it's time to move them into the plugins folder.

```
<user>@<machine>:~/neo4j$ sh -x scripts/move.sh
+ mv install/apoc-4.3.0.2-all.jar neo4j-enterprise-4.3.4/plugins
+ mv install/apoc-couchbase-dependencies-4.3.0.2.jar neo4j-enterprise-4.3.4/plugins
+ mv install/apoc-email-dependencies-4.3.0.2.jar neo4j-enterprise-4.3.4/plugins
+ mv install/apoc-mongodb-dependencies-4.3.0.2.jar neo4j-enterprise-4.3.4/plugins
+ mv install/apoc-nlp-dependencies-4.3.0.2.jar neo4j-enterprise-4.3.4/plugins
+ mv install/apoc-redis-dependencies-4.3.0.2.jar neo4j-enterprise-4.3.4/plugins
+ mv install/apoc-xls-dependencies-4.3.0.2.jar neo4j-enterprise-4.3.4/plugins
+ mv install/neo4j-graph-data-science-1.7.0.jar neo4j-enterprise-4.3.4/plugins
```
And verify that things match up ...
```
<user>@<machine>:~/neo4j$ ls -l neo4j-enterprise-4.3.4/plugins/
...     2217 ... README.txt
... 23553822 ... apoc-4.3.0.2-all.jar
... 13429472 ... apoc-couchbase-dependencies-4.3.0.2.jar
...   709134 ... apoc-email-dependencies-4.3.0.2.jar
...  1483696 ... apoc-mongodb-dependencies-4.3.0.2.jar
... 10848419 ... apoc-nlp-dependencies-4.3.0.2.jar
...  5623391 ... apoc-redis-dependencies-4.3.0.2.jar
... 13956780 ... apoc-xls-dependencies-4.3.0.2.jar
... 38705786 ... neo4j-graph-data-science-1.7.0.jar
```

With that done, it’s time for some basic customization ...


## Five - Settings
Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below (that you downloaded earlier) fixes what needs fixing and also sets the initial password for the database to **trinity**. Alternatively you can also modify the **neo4j.conf** and **apoc.conf** files manually, the statement shows all the changes you need to make.

```
<user>@<machine>:~/neo4j$ sh -x scripts/settings.sh
Selecting JVM - Version:11.0.12, Name:OpenJDK 64-Bit Server VM, Vendor:Azul Systems, Inc.
Changed password for user 'neo4j'.

<user>@<machine>:~/neo4j$ tail -n 14 neo4j-enterprise-4.3.4/conf/neo4j.conf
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
browser.remote_content_hostname_whitelist=*

<user>@<machine>:~/neo4j$ cat neo4j-enterprise-4.3.4/conf/apoc.conf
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
<yourlocation>/neo4j/zulu11.50.19-ca-jre11.0.12-linux_x64
<user>@<machine>:~/neo4j$ neo4j-enterprise-4.3.4/bin/neo4j console
Directories in use:
home:         /home/<user>/neo4j/neo4j-enterprise-4.3.4
config:       /home/<user>/neo4j/neo4j-enterprise-4.3.4/conf
logs:         /home/<user>/neo4j/neo4j-enterprise-4.3.4/logs
plugins:      /home/<user>/neo4j/neo4j-enterprise-4.3.4/plugins
import:       /home/<user>/neo4j/neo4j-enterprise-4.3.4/import
data:         /home/<user>/neo4j/neo4j-enterprise-4.3.4/data
certificates: /home/<user>/neo4j/neo4j-enterprise-4.3.4/certificates
licenses:     /home/<user>/neo4j/neo4j-enterprise-4.3.4/licenses
run:          /home/<user>/neo4j/neo4j-enterprise-4.3.4/run
Starting Neo4j.
WARNING: Max 4096 open files allowed, minimum of 40000 recommended. See the Neo4j manual.
2021-09-23 11:18:16.803+0000 INFO  Starting...
2021-09-23 11:18:18.152+0000 INFO  ======== Neo4j 4.3.4 ========
2021-09-23 11:18:20.034+0000 INFO  Called db.clearQueryCaches(): Query cache already empty.
2021-09-23 11:18:34.374+0000 INFO  Bolt enabled on [0:0:0:0:0:0:0:0%0]:7687.
2021-09-23 11:18:35.069+0000 INFO  Remote interface available at http://localhost:7474/
2021-09-23 11:18:35.070+0000 INFO  Started.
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
neo4j-enterprise-4.3.4/bin/neo4j console
```
