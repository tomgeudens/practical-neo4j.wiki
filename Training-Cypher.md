**Context**: Cut-and-paste commands for the **Cypher** training.

**Prerequisite**: This document will assume you have a Neo4j instance running and are connected to it either with the Neo4j Browser or the Neo4j Cypher Shell. You also need to have the movies database loaded and active (see [Bulk Loading](https://github.com/tomgeudens/practical-neo4j/wiki/Training-Bulk-Loading-File-Based) scripts).

## Pattern & Projection

You could have a projection without a pattern ... but it's rarely useful
```
RETURN "just a projection" AS YesThisWorks;
```

Pattern and projection ... much better
```
MATCH (p:Person {name: "Tom Hanks"})
RETURN p;
```

## The Pattern can go places

Are these three the same? They **look** like they should be ...
```
MATCH (p1:Person {name: "Tom Hanks"})-[:ACTED_IN]->(m:Movie)<-[:ACTED_IN]-(p2:Person),
(m)<-[:ACTED_IN]-(p3:Person)
RETURN p1.name, p2.name, p3.name;

MATCH (p1:Person {name: "Tom Hanks"})-[:ACTED_IN]->(m:Movie)<-[:ACTED_IN]-(p2:Person)
MATCH (m)<-[:ACTED_IN]-(p3:Person)
RETURN p1.name, p2.name, p3.name;

MATCH (p1:Person {name: "Tom Hanks"})-[:ACTED_IN]->(m:Movie)
MATCH (m)<-[:ACTED_IN]-(p2:Person)
MATCH (m)<-[:ACTED_IN]-(p3:Person)
RETURN p1.name, p2.name, p3.name;
```

## And so can the projection

This is how you control what a Cypher query delivers to your application!
```
MATCH (p:Person {name: "Tom Hanks"})-[a:ACTED_IN]->(m:Movie)
RETURN {name: p.name, randomrole: apoc.coll.randomItem(a.roles), title: m.title} as result;
```

## Where makes it conditional

This is 100% equivalent to the first "Tom Hanks" query we did ...
```
MATCH (p:Person)
WHERE p.name = "Tom Hanks"
RETURN p;
```

## Where can check patterns

But it can't create variables ...
```
MATCH (p:Person)
WHERE EXISTS( (p)-[:DIRECTED]->() )
RETURN p.name;

// Does not work ...
MATCH (p:Person)
WHERE EXISTS( (p)-[:DIRECTED]->(m) )
RETURN p.name, m.title;

```

## Use EXISTS avoid NULL

Yep, Naomi Harris was **never** born!
```
MATCH (p:Person)
WHERE NOT EXISTS( p.born )
RETURN p.name;
```

## Excluding oneself

You'll see this **a lot**
```
MATCH (p1:Person {name: "Tom Hanks"})-[:ACTED_IN]->(m:Movie)<-[:ACTED_IN]-(p2:Person)
MATCH (m)<-[:ACTED_IN]-(p3:Person)
WHERE p1 <> p3 AND p2 <> p3
RETURN p1.name, p2.name, p3.name;
```

## Human profiling is illegal

But perfectly acceptable in a Cypher query ...
```
PROFILE MATCH (p:Person)
WHERE p.name = "Tom Hanks"
RETURN p;

PROFILE MATCH (p:Person {name: "Tom Hanks"})
RETURN p;
```

## I can even EXPLAIN it to you

Why would I even need this though?
```
EXPLAIN MATCH (p:Person)
WHERE p.name = "Tom Hanks"
RETURN p;
```

## Projection just as you know it

Just like the old days ...
```
MATCH (m:Movie {title: "The Matrix"})<-[a:ACTED_IN]-(p:Person)
RETURN m.title AS title, p.name AS name
ORDER BY name DESC
SKIP 1 LIMIT 2;
```

## Projection as you don't know it

Dude, where's my GROUP BY?
```
MATCH (m:Movie {title: "The Matrix"})<-[a:ACTED_IN]-(p:Person)
RETURN m.title AS title, collect(p.name) AS cast, count(p) as sizecast;
```

So is this the **same** then?
```
MATCH (m:Movie {title: "The Matrix"})<-[a:ACTED_IN]-(p:Person)
RETURN m.title AS title, m.released as released, collect(p.name) AS cast, count(p) as sizecast;
```

*Did you notice **Emil Eifrem**, our fearless leader, injected himself into The Matrix again?*

## Intermediate projection

With great power comes great responsibility!
```
MATCH (m:Movie)<-[a:ACTED_IN]-(p:Person)
WITH m.title AS title, m.released as released, collect(p.name) AS cast
RETURN title, released, cast, size(cast) as sizecast

MATCH (m:Movie)<-[a:ACTED_IN]-(p:Person)
WITH m.title AS title, m.released as released, collect(p.name) AS cast
ORDER BY size(cast) DESC
WHERE size(cast) > 4
RETURN title, released, cast, size(cast) as sizecast

MATCH (m:Movie)<-[a:ACTED_IN]-(p:Person)
WITH m, collect(p) as actors, avg(2021 - p.born) as averageageinmovie
UNWIND actors as actor
RETURN m.title, actor.name, 2021 - actor.born as actorage,  2021 - actor.born - averageageinmovie as agegapinmovie

// don't execute
LOAD CSV WITH HEADERS FROM "file:///movies/people.csv" AS row
WITH row
// rest of the query, doesn't matter, this is just an example, don't execute it
```

## Pattern Comprehension

Before blindly cutting-and-pasting the second one, think for a moment, why doesn't the first command do what you want?
```
MATCH (p:Person)-[:ACTED_IN]->(m:Movie)
WITH p, count(m) as acts
MATCH (p)-[:DIRECTED]->(m:Movie)
RETURN p.name, acts, count(m) as directs;

MATCH (p:Person)
RETURN p.name, size([(p)-[:ACTED_IN]->(m:Movie) | m]) as acts, size([(p)-[:DIRECTED]->(m:Movie) | m]) as directs;
```

## Please don't

Cypher will hate you ... *and remember what he did to Dozer, Apoc and Switch (in the movie)*
```
MATCH (p:Person)
OPTIONAL MATCH (p)-[:ACTED_IN]->(m:Movie)
WITH p, count(m) as acts
OPTIONAL MATCH (p)-[:DIRECTED]->(m:Movie)
RETURN p.name, acts, count(m) as directs;
```

## Create

Please replace my name with yours in all of the below statements
```
CREATE (:Person {name: "Tom Geudens", born: 1972});
```

## MERGE and SET

Actually, good practice for a bulk loading pipeline ...
```
MATCH (p:Person {name: "Tom Geudens"})
MATCH (m:Movie {title: "The Matrix"})
MERGE (p)-[i:IS_FAN_OF]->(m)
ON CREATE SET i.since = "he joined Neo4j", i.count=1
ON MATCH SET i.count = i.count + 1
RETURN p.name, i.since, i.count, m.title;
```

## Delete

Of course you can't delete me, I'm **the one** ...
```
MATCH (p:Person {name: "Tom Geudens"})
DELETE p;
```

## Detach Delete

Do not execute this
```
MATCH (p:Person {name: "Tom Geudens"})
DETACH DELETE p;
```

## Delete again

This is how you should do it ...
```
MATCH (p:Person {name: "Tom Geudens"})-[r]-()
// you could possibly do something with r here
DELETE r;

MATCH (p:Person {name: "Tom Geudens"})
DELETE p;
```

## SET/REMOVE revisited

Well, since he's there, might as well put him to use ...
```
MATCH (p:Person {name: "Emil Eifrem"})
SET p.actor = false, p:CEO;

MATCH (c:CEO)
REMOVE c.actor, c:CEO;
```

## Recommendations

Who should play with Tom
```
MATCH (tom:Person {name: "Tom Hanks"})-[:ACTED_IN]->(m1)<-[:ACTED_IN]-(coActors:Person)-[:ACTED_IN]->(m2)<-[:ACTED_IN]-(cocoActors:Person)
WHERE NOT (tom)-[:ACTED_IN]->()<-[:ACTED_IN]-(cocoActors)
AND tom <> cocoActors
RETURN cocoActors.name AS Recommended, count(*) AS Strength ORDER BY Strength DESC;
```
