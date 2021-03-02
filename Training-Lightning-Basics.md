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
