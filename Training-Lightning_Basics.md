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

