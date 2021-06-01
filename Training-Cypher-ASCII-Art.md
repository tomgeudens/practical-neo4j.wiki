**Context**: Cut-and-paste commands for the **Cypher ASCII Art** training.

**Prerequisite**: This document will assume you have a Neo4j instance up-and-running and have loaded the basic movies dataset (using the Neo4j Browser guide).

## You wanted this, I know

```
("`-''-/").___..--''"`-._
 `6_ 6  )   `-.  (     ).`-.__.`)
 (_Y_.)'  ._   )  `._ `. ``-..-'
   _..`--'_..-_/  /--'_.'
  ((((.-''  ((((.'  (((.-'

```

## Nodes

Step **one**
```
MATCH (p:Person {name: "Tom Hanks"})-[]->()
RETURN p.name, count(*);
```

```
CREATE ();
```

```
MATCH (n) WHERE labels(n) = [] RETURN n;
```

Step **two**
```
MATCH (p:Person {name: "Tom Hanks"})-[]->(x)
RETURN p.name, x.title;
```

```
CREATE (x)
DELETE x;
```

Step **three**
```
MATCH (p:Person {name: "Tom Hanks"})-[]->(:Movie)
RETURN p.name, count(*);
```

```
CREATE (:AtLeastICanFindIt);
```

Step **four**
```
MATCH (p:Person {name: "Tom Hanks"})-[]->(f:Movie)
RETURN p.name, f.title;
```

```
CREATE (f:AtLeastICanFindIt)
RETURN labels(f);
```

Step **five**
```
CREATE (f:Movie:Person)
RETURN labels(f);
```

```
MATCH (f:Movie:Person) DELETE f;
```

## Relationships

Step **one**
```
CREATE ()-[:DOESMORETHANYOUTHINK]->();
```

```
MATCH p=()-[:DOESMORETHANYOUTHINK]->() DELETE p;
```

Step **two**
```
MATCH (p:Person {name: "Tom Hanks"})-[f:ACTED_IN]->(m:Movie)
RETURN p.name, f.roles, m.title;
```

Step **three**
```
MATCH (p:Person {name: "Tom Hanks"})-[f:ACTED_IN|DIRECTED]->(m:Movie)
RETURN p.name, count(f);
```


## Properties

Magical Mr White
```
MATCH ()-[f:ACTED_IN {roles: ["Mr. White"]}]-() RETURN f;
```
