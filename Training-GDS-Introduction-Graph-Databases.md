**Context**: Cut-and-paste commands for the **Graph Data Science - Introduction to Graph Databases** session.

**Prerequisite**: This document will assume you have a Neo4j instance running and are connected to it either with the Neo4j Browser. You also need to have the **Game of Thrones database** loaded.

## Game of Thrones Database Model

**001**
```
// make sure you're in the correct database
:use gameofthrones
```

**002**
```
// visualize the model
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

## Awesome Procedures On Cypher
Generate a UUID and return it and the versions of APOC and GDS
```
RETURN apoc.create.uuid() as uuid, apoc.version() as apocversion, gds.version() as gdsversion;
```

Find out about the signature of the apoc.help procedure
```
CALL apoc.help("help") YIELD signature 
RETURN signature;
```

Show which available procedures can load data into the database
```
CALL apoc.help("load") YIELD type, name, text, signature, core
RETURN type, name, text, signature, core;
```

## WHERE

So these are braces ...
```
MATCH (h:House {name:"Darry"})-[d:DEFENDER]->(b:Battle)
RETURN h,d,b;
```

And they are the equivalent of checking for equality
```
MATCH (h:House)-[d:DEFENDER]->(b:Battle)
WHERE h.name = "Darry"
RETURN h,d,b;
```

In the WHERE clause you have the full range of options ...
```
MATCH (p:Person)-[:BELONGS_TO]->(h:House)
WHERE p.death_year >= 300 AND p.death_year <= 1200
RETURN p.name, h.name;
```

Including doing a range query
```
MATCH (p:Person)-[:BELONGS_TO]->(h:House)
WHERE p.death_year >= 300 AND p.death_year <= 1200
RETURN p.name, h.name;
```

## Aggregation

How many persons does each house have?
```
MATCH (a:Person)-[:BELONGS_TO]->(h:House)
RETURN h.name as Housename, count(*) as Household;
```

Which commanders didn't learn the first time?
```
MATCH (ac:Person)-[:ATTACKER_COMMANDER]->(b:Battle)<-[:DEFENDER_COMMANDER]-(dc:Person)
RETURN ac.name, dc.name, count(b) AS commonBattles, collect(b.name) AS battlenames
ORDER BY commonBattles DESC LIMIT 5;
```

## Deduplication

Just Jon, right?
```
MATCH (p:Person {name: "Jon Snow"})-[:INTERACTS]->() 
RETURN p;
```

Counting Jon
```
MATCH (p:Person {name: "Jon Snow"})-[:INTERACTS]->() 
RETURN count(p);
```

I am the only Jon
```
MATCH (p:Person {name: "Jon Snow"})-[:INTERACTS]->() 
RETURN DISTINCT p;
```

## WITH

The point of the query is moot, but it shows what WITH can do ...
```
MATCH (p:Person)-[:ATTACKER_COMMANDER]->(b:Battle)
WITH p.name as name, count(*) AS numBattles, collect(b.name) as battles
WHERE numBattles = 2
RETURN name, numBattles, battles;
```

## UNWIND

How many results come out?
```
WITH range(1,5) as acollection
UNWIND acollection as arow
WITH arow, acollection, apoc.coll.shuffle(acollection) as ashuffle
UNWIND ashuffle as anotherrow
RETURN arow, anotherrow, acollection,ashuffle;
```

An aggressive lot, these ...
```
MATCH (a:House)-[:ATTACKER]->()
WITH collect(DISTINCT a) AS attackers
MATCH (d:House)-[:DEFENDER]->()
WITH attackers, collect(DISTINCT d) AS defenders
UNWIND apoc.coll.removeAll(attackers,defenders) AS houses
RETURN  houses.name as Names;
```
