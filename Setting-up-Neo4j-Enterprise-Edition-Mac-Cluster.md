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
```
