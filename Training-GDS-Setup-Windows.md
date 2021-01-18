**Context**: This document provides the instructions to do a manual setup of the databases for the **Graph Data Science** training. 

**Prerequisite**: The document will assume you have done a [Setup Neo4j Enterprise on Windows (4.2)](https://github.com/tomgeudens/practical-neo4j/wiki/Setting-up-Neo4j-Enterprise-Edition-Windows) and have an instance running in a regular (non-elevated) **powershell** window.

**Version**: this document is current for version **4.2.2**

**Last Update**: 2021/01/18 - Creation of this document

## One - Location Location Location
While the database is running in one **powershell** window, we are going to position ourselves in a **second** window. This document will assume you did the installation in **C:\users\<your user>\Documents**, please adapt the instructions to your installation folder if necessary.

```
PS C:\Users\Your User> $PSVersionTable
Name                           Value
----                           -----
PSVersion                      7.1.1
...
PS C:\Users\Your User> cd .\Documents\neo4j\
PS C:\Users\Your User\Documents\neo4j> Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy ByPass
PS C:\Users\Your User\Documents\neo4j>
```

## Two - Downloading the database dumps
In this step a subfolder **dump** will be created and the following files will be put into it :
What | Location
---- | --------
Game Of Thrones GDS Dump | [dump/gds_gameofthrones.dump](https://github.com/tomgeudens/practical-neo4j/raw/master/data/gds_gameofthrones.dump)
Paysim GDS Dump | [dump/gds_paysim.dump](https://github.com/tomgeudens/practical-neo4j/raw/master/data/gds_paysim.dump)

The instructions below will accomplish this
```
PS C:\Users\Your User\Documents\neo4j> mkdir dump
PS C:\Users\Your User\Documents\neo4j> $WebClient = New-Object System.Net.WebClient
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://github.com/tomgeudens/practical-neo4j/raw/master/data/gds_gameofthrones.dump", (Get-Location).Path + "\dump\gds_gameofthrones.dump")
PS C:\Users\Your User\Documents\neo4j> $WebClient.DownloadFile("https://github.com/tomgeudens/practical-neo4j/raw/master/data/gds_paysim.dump", (Get-Location).Path + "\dump\gds_paysim.dump")
```

Do check that the sizes match with yours !

```
PS C:\Users\Your User\Documents\neo4j> dir .\dump\*.dump

...    Length Name
...    ------ ----
...   2830323 gds_gameofthrones.dump
...  74003647 gds_paysim.dump
```

## Three - Loading the dumps
The beauty of the Neo4j 4.x release is that we can create new databases on the fly and load them offline. And that's exactly what we are going to do now ... Make sure to verify your counts match up with what is shown here!

```
PS C:\Users\Your User\Documents\neo4j> . .\scripts\environment.ps1
PS C:\Users\Your User\Documents\neo4j> .\neo4j-enterprise-4.2.2\bin\neo4j-admin.ps1 load --from=dump\gds_gameofthrones.dump --database=gameofthrones
Done: 81 files, 21.12MiB processed.
PS C:\Users\Your User\Documents\neo4j> .\neo4j-enterprise-4.2.2\bin\neo4j-admin.ps1 load --from=dump\gds_paysim.dump --database=paysim
Done: 108 files, 314.2MiB processed.

PS C:\Users\Your User\Documents\neo4j> .\neo4j-enterprise-4.2.2\bin\cypher-shell.bat -u neo4j -p trinity -d system "CREATE DATABASE gameofthrones;"
PS C:\Users\Your User\Documents\neo4j> .\neo4j-enterprise-4.2.2\bin\cypher-shell.bat -u neo4j -p trinity -d system "CREATE DATABASE paysim;"

PS C:\Users\Your User\Documents\neo4j> .\neo4j-enterprise-4.2.2\bin\cypher-shell.bat -u neo4j -p trinity -d gameofthrones "MATCH () RETURN count(*);"
+----------+
| count(*) |
+----------+
| 2642     |
+----------+
PS C:\Users\Your User\Documents\neo4j> .\neo4j-enterprise-4.2.2\bin\cypher-shell.bat -u neo4j -p trinity -d paysim "MATCH () RETURN count(*);"
+----------+
| count(*) |
+----------+
| 332948   |
+----------+
```

You can now exit this **powershell** window, the running instance (leave that one running obviously) is ready (and waiting) for the **Graph Data Science** training.

**Enjoy!**
