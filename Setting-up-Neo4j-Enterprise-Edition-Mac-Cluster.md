**Disclaimer**: TODO

**Version**: this document is current for version **4.1.2**

**Last Update**: 2020/10/01 - GDS update and Neo4j Server update

**Important** : All of the below is executed in the Terminal app !

## Zero - Prerequisite

Install Neo4j Enterprise on your machine following this procedure. Do **not** start the instance at the end though!

[Setup Neo4j Enterprise on Mac (4.1)](https://github.com/tomgeudens/practical-neo4j/wiki/Setting-up-Neo4j-Enterprise-Edition-Mac)

## One - Location Location Location

Everything that follows will assume that you are positioned in the neo4j folder (where you should be if you did the above correctly).

Now, four more scripts need to be put in the scripts folder. You can download these from here :
* [cluster_copy.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/cluster_copy.sh)
* [cluster_settings.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/cluster_settings.sh)
* [cluster_start.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/cluster_start.sh)
* [cluster_stop.sh](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/cluster_stop.sh)


```
<machine>:neo4j <user>$ curl -o "scripts/cluster_copy.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/cluster_copy.sh
<machine>:neo4j <user>$ curl -o "scripts/cluster_settings.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/cluster_settings.sh
<machine>:neo4j <user>$ curl -o "scripts/cluster_start.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/cluster_start.sh
<machine>:neo4j <user>$ curl -o "scripts/cluster_stop.sh" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/mac/cluster_stop.sh
```
Do verify the sizes match up ...
```
<machine>:neo4j <user>$ ls -l scripts/cluster_*
...   126 ... scripts/cluster_copy.sh
...  2890 ... scripts/cluster_settings.sh
...   130 ... scripts/cluster_start.sh
...   129 ... scripts/cluster_stop.sh

```

## Two - Setup the cluster

The scripts will make a copy of the installation directory for each of the cores (currently fixed at 3) and put the necessary settings in each of the neo4j.conf files.
```
<machine>:neo4j <user>$ sh -x scripts/cluster_copy.sh
<machine>:neo4j <user>$ sh -x scripts/cluster_settings.sh
```

## Three - Running the cluster

The script will start the three core instances in the background, you can follow up the starting by running a tail on the neo4j.log of each ... this will also tell you on what ports you can reach bolt and the browser.
```
<machine>:neo4j <user>$ sh -x scripts/cluster_start.sh
<machine>:neo4j <user>$ tail -f neo4j-enterprise-4.1.2_1/log/neo4j.log
<machine>:neo4j <user>$ tail -f neo4j-enterprise-4.1.2_2/log/neo4j.log
<machine>:neo4j <user>$ tail -f neo4j-enterprise-4.1.2_3/log/neo4j.log
```
