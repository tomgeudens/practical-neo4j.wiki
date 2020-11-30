**Context**: Cut-and-paste commands for the **Cypher** training.

**Prerequisite**: This document will assume you have a Neo4j instance running and are connected to it either with the Neo4j Browser or the Neo4j Cypher Shell. You also need to have the movies database loaded and active (see [Bulk Loading](https://github.com/tomgeudens/practical-neo4j/wiki/Training-Bulk-Loading) scripts).

## Pattern & Projection

You could have a projection without a pattern ... but it's rarely useful
```
RETURN "just a projection" AS YesThisWorks;

MATCH (p:Person {name: "Tom Hanks"})
RETURN p;
```

## The Pattern can go places

Are these three the same? They **look** like they should be ...
```
MATCH (p1:Person {name: "Tom Hanks"})-[:ACTED_IN]-(m:Movie)-[:ACTED_IN]-(p2:Person),
(m)-[:ACTED_IN]-(p3:Person)
RETURN p1.name, p2.name, p3.name;

MATCH (p1:Person {name: "Tom Hanks"})-[:ACTED_IN]-(m:Movie)-[:ACTED_IN]-(p2:Person)
MATCH (m)-[:ACTED_IN]-(p3:Person)
RETURN p1.name, p2.name, p3.name;

MATCH (p1:Person {name: "Tom Hanks"})-[:ACTED_IN]-(m:Movie)
MATCH (m)-[:ACTED_IN]-(p2:Person)
MATCH (m)-[:ACTED_IN]-(p3:Person)
RETURN p1.name, p2.name, p3.name;
```
