**Disclaimer**: TODO

**Version**: this document is current for version **4.1.2**

**Last Update**: 2020/10/01 - GDS update and Neo4j Server update

**Important**: All of the below is executed in a `PowerShell` window.

## One - Location Location Location

This document will assume everything (software, installation, database) is going to happen in a single **neo4j** folder (which is created below). This folder must reside in a location that is writable for the user with which you are logged on. No elevated rights will be needed (and try to avoid using an Administrator user). The **C:\users\<your user>\Documents** folder is perfect.

```
PS C:\Users\<youruser>\Documents> md neo4j
PS C:\Users\<youruser>\Documents> cd neo4j
PS C:\Users\<youruser>\Documents\neo4j> md scripts
```

Everything that follows will assume that you are positioned in the neo4j folder !

You need to download the following script into your scripts folder:
* [Setup-Windows-Cluster.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/Setup-Windows-Cluster.ps1)

```
PS C:\Users\<youruser>\Documents\neo4j> curl -o "scripts/Setup-Windows-Cluster.ps1" https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/Setup-Windows-Cluster.ps1
```

Do verify the sizes match up ...
```
PS C:\Users\<youruser>\Documents\neo4j> ls .\scripts\
...       3373 Setup-Windows-Cluster.ps1
```

## Two - Run the script

There are 2 parameters to the script, `Password` - which will default to `trinity` unless you provide another, and `Start` (default `false`) - which if `true` will start the cluster after the installation is complete.

```
PS C:\Users\<youruser>\Documents\neo4j> .\scripts\Setup-Windows-Cluster.ps1
```

## Subsequent runs

Once you have a cluster setup, there is no need to set it up again! To run your cluster again, simple go to your root folder (`neo4j`) and run:

```
PS C:\Users\<youruser>\Documents\neo4j> .\scripts\Start-Windows-Cluster.ps1
```

## Notes

