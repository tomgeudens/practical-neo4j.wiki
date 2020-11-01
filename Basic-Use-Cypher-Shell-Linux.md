**Context**: The Neo4j Cypher Shell is a commandline **client** application for the Neo4j database. Like the Neo4j Browser it allows you to run queries against the database. Unlike the Neo4j Browser it has no fancy visualization of the results and can be used both interactively and in a pipeline. While the Neo4j Cypher Shell can be installed on its own, this document will assume you did either a [Setup Neo4j Enterprise on Linux Retro (3.5)](https://github.com/tomgeudens/practical-neo4j/wiki/Setting-up-Neo4j-Enterprise-Edition-Linux-Retro) or a [Setup Neo4j Enterprise on Linux (4.1)](https://github.com/tomgeudens/practical-neo4j/wiki/Setting-up-Neo4j-Enterprise-Edition-Linux).

**Last Update**: 2020/11/01 - Initial document

## One - Location Location Location

The installations mentioned above create a **neo4j** folder somewhere on your system and put the database and assorted (correct Java, plugins, ...) in there as well.

If you have the database running in **console** mode (as those installations recommend), you should at this point open a **second** terminal window and in that one also position yourself in that folder. Everything that follows will go from that assumption!

Verify you are in the right spot
```
<user>@<machine>:~/neo4j$ . ./scripts/environment.sh
<user>@<machine>:~/neo4j$ ls -l $NEO4J_HOME/bin/tools/cypher-shell.jar
```
