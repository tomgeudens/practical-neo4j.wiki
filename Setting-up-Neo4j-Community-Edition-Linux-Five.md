**Disclaimer**: Following the procedure in this document does not guarantee a setup fit for production. It applies a number of best practices, no more, no less. Please adapt the configuration according to your chosen infrastructure and requirements.

**Version**: this document is current for version **5.26.34**

**Last Update**: 2026/12/06 - Neo4j 5.26.34, GDS 2.13.15, Java 17.0.21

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
* [version.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/version.sh)
* [download.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/download.sh)
* [unpack.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/unpack.sh)
* [move.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/move.sh)
* [settings.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/settings.sh)
* [environment.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/environment.sh)

```
<user>@<machine>:~/neo4j$ wget -O "scripts/version.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/version.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/download.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/download.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/unpack.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/unpack.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/move.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/move.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/settings.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/settings.sh
<user>@<machine>:~/neo4j$ wget -O "scripts/environment.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/environment.sh
```
Do verify the sizes match up ...
```
<user>@<machine>:~/neo4j$ ls -l scripts/
...  597 ... download.sh
...  224 ... environment.sh
...  230 ... move.sh
... 2420 ... settings.sh
...  253 ... unpack.sh
...  235 ... version.sh
```

## Two - Downloading the softwares
In this step a subfolder **install** will be created and the following softwares will be put into it :

What | Location
---- | --------
Java JRE | [install/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz](https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz)
Neo4j Enterprise Server | [install/neo4j-community-5.26.34-unix.tar.gz](https://neo4j.com/artifact.php?name=neo4j-community-5.26.34-unix.tar.gz)
GDS library | [install/neo4j-graph-data-science-2.13.15.zip](https://graphdatascience.ninja/neo4j-graph-data-science-2.13.15.zip)

The instructions below will use a simple script to accomplish this. Note that this is one of the scripts you downloaded earlier.

```
<user>@<machine>:~/neo4j$ sh -x scripts/download.sh
<user>@<machine>:~/neo4j$ ls -l install/
... 139661386 ... neo4j-community-5.26.34-unix.tar.gz
...  57892505 ... neo4j-graph-data-science-2.13.15.zip
...  46737725 ... OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz
```

Do check that the sizes match with yours !

## Three - Unpacking the softwares

In this step, everything that is compressed will be unpacked. Typically that's the Neo4j software, the Java software and the Graph Data Science zip.

```
<user>@<machine>:~/neo4j$ sh -x scripts/unpack.sh
+ tar -xzf install/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz
+ tar -xzf install/neo4j-community-5.26.34-unix.tar.gz
+ unzip -q install/neo4j-graph-data-science-2.13.15.zip -d install

<user>@<machine>:~/neo4j$ ls -l
... install
... jdk-17.0.21.1+2-jre
... neo4j-community-5.26.34
... scripts
```

## Four - Move plugins in place
With all the plugins now in jar form, it's time to move them into the plugins folder.

```
<user>@<machine>:~/neo4j$ sh -x scripts/move.sh
+ mv neo4j-community-5.26.34/labs/apoc-5.26.34-core.jar neo4j-community-5.26.34/plugins
+ mv install/neo4j-graph-data-science-2.13.15.jar neo4j-community-5.26.34/plugins
```
And verify that things match up ...
```
<user>@<machine>:~/neo4j$ ls -l neo4j-community-5.26.34/plugins/
...  3077070 ... apoc-5.26.34-core.jar
... 65771848 ... neo4j-graph-data-science-2.13.15.jar
...     2217 ... README.txt
```

With that done, it’s time for some basic customization ...


## Five - Settings
Most of the default settings of Neo4j are fine for the purposes of a training or experimentation, but not all. The script below (that you downloaded earlier) fixes what needs fixing and also sets the initial password for the database to **morpheus**. Alternatively you can also modify the **neo4j.conf** and **apoc.conf** files manually, the statement shows all the changes you need to make.

```
<user>@<machine>:~/neo4j$ sh -x scripts/settings.sh
Changed password for user 'neo4j'. IMPORTANT: this change will only take effect if performed before the database is started for the first time.

<user>@<machine>:~/neo4j$ tail -n 16 neo4j-community-5.26.34/conf/neo4j.conf
# Custom - Generic
server.config.strict_validation.enabled=false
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

<user>@<machine>:~/neo4j$ cat neo4j-community-5.26.34/conf/apoc.conf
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
<yourlocation>/neo4j/jdk-17.0.21.1+2-jre
<user>@<machine>:~/neo4j$ neo4j-community-5.26.34/bin/neo4j console
Directories in use:
home:         /home/<user>/neo4j-community-5.26.34
config:       /home/<user>/neo4j-community-5.26.34/conf
logs:         /home/<user>/neo4j-community-5.26.34/logs
plugins:      /home/<user>/neo4j-community-5.26.34/plugins
import:       /home/<user>/neo4j-community-5.26.34/import
data:         /home/<user>/neo4j-community-5.26.34/data
certificates: /home/<user>/neo4j-community-5.26.34/certificates
licenses:     /home/<user>/neo4j-community-5.26.34/licenses
run:          /home/<user>/neo4j-community-5.26.34/run
Starting Neo4j.
2026-12-06 08:04:56.203+0000 INFO  Logging config in use: File '<yourlocation>/neo4j-community-5.26.34/conf/user-logs.xml'
2026-12-06 08:04:56.214+0000 INFO  Starting...
2026-12-06 08:04:56.770+0000 INFO  This instance is ServerId{xxxxxxxx} (xxxxxxxx-yyyy-zzzz-aaaa-bbbbbbbbbbbb)
2026-12-06 08:04:57.391+0000 INFO  ======== Neo4j 5.26.34 ========
2026-12-06 08:04:57.508+0000 INFO  GDS license file: null
2026-12-06 08:04:57.508+0000 INFO  GDS license state: unlicensed
2026-12-06 08:04:57.509+0000 INFO  Prometheus: disabled
2026-12-06 08:04:57.509+0000 WARN  GDS metrics disabled
2026-12-06 08:04:57.512+0000 INFO  Progress tracking: enabled
2026-12-06 08:04:57.512+0000 INFO  Memory usage guard: minimum estimate
2026-12-06 08:04:57.514+0000 INFO  Register GDS Memory Facade...
2026-12-06 08:04:57.514+0000 INFO  GDS Memory Facade registered.
2026-12-06 08:04:57.517+0000 INFO  Building Graph Data Science extension...
2026-12-06 08:04:57.518+0000 INFO  Register Graph Data Science...
2026-12-06 08:04:57.519+0000 INFO  Graph Data Science registered.
2026-12-06 08:04:57.519+0000 INFO  Register Metrics...
2026-12-06 08:04:57.519+0000 INFO  Metrics registered.
2026-12-06 08:04:57.519+0000 INFO  Register Model Catalog...
2026-12-06 08:04:57.519+0000 INFO  Model Catalog registered.
2026-12-06 08:04:57.520+0000 INFO  Register Task Registry Factory...
2026-12-06 08:04:57.520+0000 INFO  Task Registry Factory registered.
2026-12-06 08:04:57.520+0000 INFO  Register Task Store...
2026-12-06 08:04:57.520+0000 INFO  Task Store registered.
2026-12-06 08:04:57.520+0000 INFO  Register User Log Registry Factory...
2026-12-06 08:04:57.520+0000 INFO  User Log Registry Factory registered.
2026-12-06 08:04:57.521+0000 INFO  Graph Data Science extension built.
2026-12-06 08:04:57.521+0000 INFO  Building Graph Data Science Extras extension...
2026-12-06 08:04:57.521+0000 INFO  Register Graph Data Science Extras...
2026-12-06 08:04:57.521+0000 INFO  Graph Data Science Extras registered.
2026-12-06 08:04:57.522+0000 INFO  Graph Data Science Extras extension built.
2026-12-06T08:04:57.564357636Z main WARN The use of package scanning to locate Log4j plugins is deprecated.
Please remove the `packages` attribute from your configuration file.
See https://logging.apache.org/log4j/2.x/faq.html#package-scanning for details.
2026-12-06 08:05:05.474+0000 INFO  Bolt enabled on 0.0.0.0:7687.
2026-12-06 08:05:06.158+0000 INFO  HTTP enabled on 0.0.0.0:7474.
2026-12-06 08:05:06.159+0000 INFO  Remote interface available at http://localhost:7474/
2026-12-06 08:05:06.161+0000 INFO  id: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
2026-12-06 08:05:06.161+0000 INFO  name: system
2026-12-06 08:05:06.161+0000 INFO  creationDate: 2026-12-06T09:04:58.138+01:00
2026-12-06 08:05:06.161+0000 INFO  Started.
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
wget -O "scripts/version.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/version.sh
wget -O "scripts/download.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/download.sh
wget -O "scripts/unpack.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/unpack.sh
wget -O "scripts/move.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/move.sh
wget -O "scripts/settings.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/settings.sh
wget -O "scripts/environment.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fiveohandbeyond/ce/linux/environment.sh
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
neo4j-community-5.26.34/bin/neo4j console
```
