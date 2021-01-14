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

## Plain MATCH

Finds and returns all nodes in the database
```
MATCH (n)
RETURN n;
```

## Label MATCH

Find and return all House nodes in the database
```
MATCH (n:House)
RETURN n;
```

Find and return all Person nodes in the database that also have the King and the Dead label
```
MATCH (n:Person:King:Dead)
RETURN n;
```

## Relationships

Which houses where present in which battles?
```
MATCH (h:House)-[]->(b:Battle)
RETURN h.name, b.name;
```

Which houses where present in which battles (condensed syntax)?
```
MATCH (h:House)-->(b:Battle)
RETURN h.name, b.name;
```

Which houses attacked in which battles?
```
MATCH (h:House)-[a:ATTACKER]->(b:Battle)
RETURN h,a,b LIMIT 30;
```

Which houses attacked or defended in which battles?
```
MATCH (h:House)-[ad:ATTACKER|DEFENDER]->(b:Battle)
RETURN h,ad,b LIMIT 30;
```
