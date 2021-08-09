**Context**: Information for the **Backup & Recovery** training.

**Prerequisite**: The document will assume you have done a [Setup Neo4j Enterprise on Windows (4.3)](https://github.com/tomgeudens/practical-neo4j/wiki/Setting-up-Neo4j-Enterprise-Edition-Windows) and have an instance running in a regular (non-elevated) **powershell** window.

## Setting the stage

If you have at least one modestly sized database running on your instance, you can use that for the remainder of this training. The instructions will assume this is the **neo4j** database, adapt accordingly if it is not.

If you don't have any data loaded yet, we're going to load the example movies set. Fire up a regular webbrowser (a recent Chrome, Firefox, Microsoft Edge or Opera GX are all fine, Microsoft IE and Safari may give issues) and browse to your [running instance](http://localhost:7474). Log on to the default database (username is **neo4j**, password is **trinity**).

```
:use neo4j
```

```
:play movies
```

And run the create script on the second page of that guide. Additionally, create the following constraints and index.

```
CREATE CONSTRAINT uc_Movie_title ON (m:Movie) ASSERT m.title IS UNIQUE;
CREATE CONSTRAINT uc_Person_name ON (p:Person) ASSERT p.name IS UNIQUE;
CREATE INDEX index_Movie_tagline FOR (m:Movie) ON (m.tagline);
```

With the data loaded, open a **second** powershell window. Position yourself once more in the **neo4j** folder.

First check that you are in the right spot
```
dir

d----    __/__/2021     __:__         install
d----    __/__/2021     __:__         neo4j-enterprise-4.3.2
d----    __/__/2021     __:__         scripts
d----    __/__/2021     __:__         zulu11.50.19-ca-jre11.0.12-win_x64
```

Create some additional folders
```
mkdir dump
mkdir backup
```

And verify
```
dir

d----    __/__/2021     __:__         backup
d----    __/__/2021     __:__         dump
d----    __/__/2021     __:__         install
d----    __/__/2021     __:__         neo4j-enterprise-4.3.2
d----    __/__/2021     __:__         scripts
d----    __/__/2021     __:__         zulu11.50.19-ca-jre11.0.12-win_x64
```

Last but not least, set the enviroment 
```
. .\scripts\environment.ps1
```
**Note** that there are two dots (with a blank in between) there. All that follows will assume you have done this and are positioned right here. So if you have to do it over, position again, verify and set the enviroment again.

## Dump

Stop the database
```
.\neo4j-enterprise-4.3.2\bin\cypher-shell.bat -u neo4j -p trinity -d system "STOP DATABASE neo4j;"
```

Check that it worked
```
.\neo4j-enterprise-4.3.2\bin\cypher-shell.bat -u neo4j -p trinity -d system "SHOW DATABASES;"
```

Take the dump
```
.\neo4j-enterprise-4.3.2\bin\neo4j-admin.ps1 dump --database=neo4j --to=..\dump\neo4j.dump
```

Verify that it worked
```
dir .\dump\neo4j.dump
```

## Load

## Backup

## Restore

## Copy

## Remote
