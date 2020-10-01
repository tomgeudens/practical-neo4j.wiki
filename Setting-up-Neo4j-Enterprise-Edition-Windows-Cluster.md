>**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

* **Version**: this document is current for version **4.1.1**

* **Last Update**: 2020/09/01 - Cluster script update

* **Important**: All of the below is executed in a `PowerShell` window.

## One - Location Location Location

This document will assume everything (software, installation, database) is going to happen in a single **neo4j** folder (which is created below). This folder must reside in a location that is writable for the user with which you are logged on. No elevated rights will be needed (and try to avoid using an Administrator user). The **C:\users\<your user>\Documents** folder is perfect.

```
PS C:\Users\<youruser>\Documents>md neo4j
PS C:\Users\<youruser>\Documents>cd neo4j
PS C:\Users\<youruser>\Documents\neo4j> md scripts
```

Everything that follows will assume that you are positioned in the neo4j folder !

You need to download the following script into your `neo4j` folder:
* [Setup-Windows-Cluster.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/Setup-Windows-Cluster.ps1)

```
PS C:\Users\<youruser>\Documents\neo4j> curl https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/Setup-Windows-Cluster.ps1 > scripts\Setup-Windows-Cluster.ps1
```

Do verify the sizes match up ...
```
PS C:\Users\<youruser>\Documents\neo4j> ls .\scripts\
...       3373 Setup-Windows-Cluster.ps1
```

**Yes** it is possible to do things completely manual, however :
* This is quite error-prone and may eat up a great deal of time in a training or experiment
* If you can not run the scripts (because of limitations on your laptop) it’s unlikely that you’ll be able to run Neo4j anyway ... (the Desktop installation will very likely also fail to start a database).

So with the script in place we are ready for the next step ...

## Two - Run the script

There are 2 parameters to the script, `Password` - which will default to `trinity` unless you provide another, and `Start` (default `false`) - which if `true` will start the cluster after the installation is complete.

```
.\scripts\Setup-Windows-Single.ps1 -Password trinity -Start true
```

## Subsequent runs

Once you have a cluster setup, there is no need to set it up again! To run your cluster again, simple go to your root folder (`neo4j`) and run:

```
.\scripts\Start-Windows-Cluster.ps1
```

## Notes

By default the script will create a cluster of size `3` - you can modify this by providing the `SizeOfCluster` parameter to the `Setup-Windows-Cluster.ps1` and `Start-Windows-Cluster.ps1` scripts.

```
.\Setup-Windows-Cluster.ps1 -SizeOfCluster 5 -Password trinity -Start true
```

and

```
.\Start-Windows-Cluster.ps1 -SizeOfCluster 5
```

If you attempt to start a cluster with a size bigger than the size you have installed, the installed instances will start, and you will see a warning message about the other instances.
