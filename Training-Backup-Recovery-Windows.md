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

## Dump

## Load

## Backup

## Restore

## Copy

## Remote
