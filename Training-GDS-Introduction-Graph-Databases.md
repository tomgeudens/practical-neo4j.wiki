**Context**: Cut-and-paste commands for the **Graph Data Science - Introduction to Graph Databases** session.

**Prerequisite**: This document will assume you have a Neo4j instance running and are connected to it either with the Neo4j Browser. You also need to have the **Game of Thrones database** loaded.

## Showing the model

Make sure you're in the correct database
```
:use gameofthrones
```

Show the model
```
CALL db.schema.visualization();
```
