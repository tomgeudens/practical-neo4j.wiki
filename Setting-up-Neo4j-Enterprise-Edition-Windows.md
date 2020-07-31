**Disclaimer**: This document aims at getting a Neo4j database up-and-running in the context of a training or experiment. It is **not** fit for production installation purposes. It also assumes a single user developer installation and is in that respect similar to a Neo4j Desktop installation (which also provides the Enterprise Edition). For that purpose the Neo4j Enterprise Edition software requires no further licensing. For any other purpose ... **it does** !

**Version**: this document is current for version **4.1.1**

**Last Update**: 2020/07/23 - APOC update

**Important**: All of the below is executed in a commandline window (cmd)  !

## One - Location Location Location

This document will assume everything (software, installation, database) is going to happen in a single **neo4j** folder (which is created below). This folder must reside in a location that is writable for the user with which you are logged on. No elevated rights will be needed (and try to avoid using an Administrator user). The **C:\users\<your user>\Documents** folder is perfect.

```
C:\Users\<youruser>\Documents>mkdir neo4j
C:\Users\<youruser>\Documents>mkdir neo4j\scripts
C:\Users\<youruser>\Documents>cd neo4j
C:\Users\<youruser>\Documents\neo4j>
```

Now, six scripts need to be put in the scripts folder. You can download these from here :
* [version.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/version.ps1)
* [download.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/download.ps1)
* [unpack.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/unpack.ps1)
* [settings.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/settings.ps1)
* [start.ps1](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/start.ps1)
* [environment.bat](https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/environment.bat)

```
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/version.ps1', 'scripts\version.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/download.ps1', 'scripts\download.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/unpack.ps1', 'scripts\unpack.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/settings.ps1', 'scripts\settings.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/start.ps1', 'scripts\start.ps1') }"
C:\Users\<youruser>\Documents\neo4j>powershell -command "& { (New-Object Net.WebClient).DownloadFile('https://raw.githubusercontent.com/tomgeudens/practical-neo4j/master/scripts/fourohandbeyond/windows/environment.bat', 'scripts\environment.bat') }"
```
Do verify the sizes match up ...

```
C:\Users\<youruser>\Documents\neo4j>dir scripts
Directory of C:\Users\<youruser>\Documents\neo4j\scripts

...       2.449 download.ps1
...         212 environment.bat
...       1.674 settings.ps1
...         599 start.ps1
...       2.343 unpack.ps1
...         186 version.ps1

6 File(s) 7.463 bytes
```

**Yes** it is possible to do things completely manual, however :
* This is quite error-prone and may eat up a great deal of time in a training or experiment
* If you can not run the scripts (because of limitations on your laptop) it’s unlikely that you’ll be able to run Neo4j anyway ... (the Desktop installation will very likely also fail to start a database).

So with the scripts in place we are ready for the next step ...

