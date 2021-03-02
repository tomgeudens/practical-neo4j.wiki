**Context**: Cut-and-paste commands for the **Lightning Basics** training.

**Prerequisite**: You are attending a Neo4j Lightning Basics training.

## Twenty Minutes

From bank to Panama
```
MATCH sg=(:Bank {name: "KBC Bank NV"})-[*]-(:Country {name: "Panama"})
RETURN sg;
```

Shortest way from bank to Panama
```
MATCH sg=shortestPath( (:Bank {name: "KBC Bank NV"})-[*]-(:Country {name: "Panama"}) )
RETURN sg;
```

The usual suspect
```
MATCH sg=(:Bank {name: "KBC Bank NV"})-[*]-(:Person {name: "Vladimir Putin"})-[*]-(:Country {name: "Panama"}) 
RETURN sg;
```

Any person
```
MATCH (:Bank {name: "KBC Bank NV"})-[*]-(x:Person)-[*]-(:Country {name: "Panama"}) 
RETURN DISTINCT x.name as suspect;
```

Flexible model in action
```
MATCH (p:Person {name: "Tom Geudens"})
SET p:Fraudster;
```

Fraudsters only
```
MATCH (f:Fraudster)
RETURN f;
```

## Cypher ASCII Art

The mysterious Mr White
```
MATCH (p:Person {name: "Tom Hanks"}) RETURN p
MATCH ()-[ai:ACTED_IN {roles: ["Mr. White"]}]-() RETURN ai
MATCH (x)-[ai:ACTED_IN {roles: ["Mr. White"]}]-(y) RETURN x.name, x.title, ai.roles, y.name, y.title
```

## Lock & Load

Inspection - Expected number of Movie nodes
```
LOAD CSV FROM 'http://data.neo4j.com/intro/movies/movies.csv'
AS row
RETURN count(*);
```

Inspection - Expected number of Person nodes
```
LOAD CSV FROM 'http://data.neo4j.com/intro/movies/people.csv'
AS row 
RETURN count(*);
```

Inspection - Expected number of DIRECTED relationships
```
LOAD CSV FROM 'http://data.neo4j.com/intro/movies/directors.csv' AS row 
RETURN count(*);
```

Inspection - Expected number of ACTED_IN relationships
```
LOAD CSV FROM 'http://data.neo4j.com/intro/movies/actors.csv' AS row 
RETURN count(*);
```

Inspection - Visually
```
LOAD CSV FROM 'http://data.neo4j.com/intro/movies/movies.csv' AS row 
RETURN * LIMIT 5;
```

Inspection - Visually ... WITH HEADERS
```
LOAD CSV WITH HEADERS FROM 'http://data.neo4j.com/intro/movies/movies.csv' AS row
RETURN row, keys(row) LIMIT 5;
```

Inspection - Casting
```
LOAD CSV WITH HEADERS FROM 'http://data.neo4j.com/intro/movies/movies.csv' AS row
RETURN row.title as title, toInteger(row.released) as released, row.tagline as tagline
ORDER BY released DESC LIMIT 10;
```

Bulk loading done wrong
```
LOAD CSV WITH HEADERS FROM 'http://data.neo4j.com/intro/movies/movies.csv' AS row
CREATE (m:Movie {title: row.title, released: toInteger(row.released), tagline: row.tagline})
RETURN m;
```

Cleanup
```
CALL apoc.periodic.commit(
 "MATCH ()-[r]->() WITH r LIMIT $limit DELETE r RETURN count(*)",
 {limit:20000}
);
CALL apoc.periodic.commit(
 "MATCH (n) WITH n LIMIT $limit DELETE n RETURN count(*)",
 {limit:20000}
);
```

Schema first
```
CREATE CONSTRAINT uc_Movie_title ON (m:Movie) ASSERT m.title IS UNIQUE;
CREATE CONSTRAINT uc_Person_name ON (p:Person) ASSERT p.name IS UNIQUE;
```

Movie nodes
```
LOAD CSV WITH HEADERS FROM 'http://data.neo4j.com/intro/movies/movies.csv' AS row
CREATE (:Movie {title: row.title, released: toInteger(row.released), tagline: row.tagline});
```

Check Movie nodes
```
MATCH (:Movie) RETURN count(*);
```

Person nodes
```
LOAD CSV WITH HEADERS FROM 'http://data.neo4j.com/intro/movies/people.csv' AS row
CREATE (:Person {name: row.name, born: toInteger(row.born)});
```

Check Person nodes
```
MATCH (:Person) RETURN count(*);
```

DIRECTED relationships
```
LOAD CSV WITH HEADERS FROM 'http://data.neo4j.com/intro/movies/directors.csv' AS row
MATCH (p:Person {name: row.person })
MATCH (m:Movie {title: row.movie})
MERGE (p)-[:DIRECTED]->(m);
```

Check DIRECTED relationships
```
MATCH ()-[:DIRECTED]->() RETURN count(*);
```

ACTED_IN relationships
```
LOAD CSV WITH HEADERS FROM 'http://data.neo4j.com/intro/movies/actors.csv'
AS row
MATCH (p:Person {name: row.person })
MATCH (m:Movie {title: row.movie})
MERGE (p)-[actedIn:ACTED_IN]->(m)
ON CREATE SET actedIn.roles = split(row.roles,';');
```

Check ACTED_IN relationships
```
MATCH ()-[:ACTED_IN]->() RETURN count(*);
```

Something weird going on here ...
```
MATCH(p:Person {name: "Tom Hanks"})-[ai:ACTED_IN]-(m:Movie) RETURN p,ai,m;
```

Something's Gotta Give
```
MATCH (m:Movie) WHERE m.title STARTS WITH "Something"
RETURN m, keys(m);
```

