**Context**: Cut-and-paste commands for the **Graph Data Science - Graph Catalog** session.

**Prerequisite**: This document will assume you have a Neo4j instance running and are connected to it either with the Neo4j Browser. You also need to have the **Game of Thrones database** loaded.

## Setup

Make sure you're in the correct database
```
:use gameofthrones
```

## Trying Mode I

Always estimate required memory first
```
CALL gds.pageRank.stream.estimate({
  nodeProjection: "Person",
  relationshipProjection: "INTERACTS"	
}) YIELD requiredMemory, nodeCount, relationshipCount
RETURN *;
```

We want Jon Snow, we want Jon Snow ...
```
CALL gds.pageRank.stream({
  nodeProjection: "Person",
  relationshipProjection: "INTERACTS"	
}) YIELD nodeId, score
RETURN gds.util.asNode(nodeId).name AS name, score
ORDER BY score DESC, name ASC
LIMIT 10;
```

## Trying Mode II

Always estimate required memory first
```
CALL gds.pageRank.stream.estimate({
  nodeQuery: "MATCH (p:Person) RETURN id(p) AS id",
  relationshipQuery: "MATCH (p1:Person)-[]->(:Battle)<-[]-(p2:Person) RETURN id(p1) AS source, id(p2) AS target"	
}) YIELD requiredMemory, nodeCount, relationshipCount
RETURN *;
```

Let the brutes come out on top ...
```
CALL gds.pageRank.stream({
  nodeQuery: "MATCH (p:Person) RETURN id(p) AS id",
  relationshipQuery: "MATCH (p1:Person)-[]->(:Battle)<-[]-(p2:Person) RETURN id(p1) AS source, id(p2) AS target"	
}) YIELD nodeId, score
RETURN gds.util.asNode(nodeId).name AS name, score
ORDER BY score DESC, name ASC
LIMIT 10;
```

## Trying Mode III

Always estimate required memory first
```
CALL gds.graph.create.cypher.estimate(
  "MATCH (p:Person) RETURN id(p) AS id",
  "MATCH (p1:Person)-[]->(:Battle)<-[]-(p2:Person) RETURN id(p1) AS source, id(p2) AS target"
) YIELD requiredMemory, nodeCount, relationshipCount
RETURN *;
```

Create the graph that can let the brutes come out on top ...
```
CALL gds.graph.create.cypher(
  "gds-brutes",
  "MATCH (p:Person) RETURN id(p) AS id",
  "MATCH (p1:Person)-[]->(:Battle)<-[]-(p2:Person) RETURN id(p1) AS source, id(p2) AS target"
) YIELD graphName, nodeCount, relationshipCount
RETURN *;
```

Let the brutes come out on top ...
```
CALL gds.pageRank.stream('gds-brutes') YIELD nodeId, score
RETURN gds.util.asNode(nodeId).name AS name, score
ORDER BY score DESC, name ASC
LIMIT 10;
```

And keep going ...
```
CALL gds.betweenness.stream('gds-brutes') YIELD nodeId, score
RETURN gds.util.asNode(nodeId).name AS name, score
ORDER BY score DESC, name ASC
LIMIT 10;
```

## Trying Mode IV

Always estimate required memory first
```
CALL gds.graph.create.estimate(
  "Person",
  "INTERACTS"
) YIELD requiredMemory, nodeCount, relationshipCount
RETURN *;
```

Create the graph that should get us Jon Snow ...
```
CALL gds.graph.create(
  "gds-interaction",
  "Person",
  "INTERACTS"
) YIELD graphName, nodeCount, relationshipCount
RETURN *;
```

We want Jon Snow, we want Jon Snow ...
```
CALL gds.pageRank.stream('gds-interaction') YIELD nodeId, score
RETURN gds.util.asNode(nodeId).name AS name, score
ORDER BY score DESC, name ASC
LIMIT 10;
```

And at last we get him ...
```
CALL gds.betweenness.stream('gds-interaction') YIELD nodeId, score
RETURN gds.util.asNode(nodeId).name AS name, score
ORDER BY score DESC, name ASC
LIMIT 10;
```

## Graph Catalog Management

I wonder what **list** does ...
```
CALL gds.graph.list();
```

Examining the brutes projection ...
```
CALL gds.graph.list('gds-brutes');
```

Examining the interaction projection ...
```
CALL gds.graph.list('gds-interaction');
```

Drop the interaction projection
```
CALL gds.graph.drop('gds-interaction');
```

And verify
```
CALL gds.graph.list();
```

A peek in the kitchen
```
CALL gds.debug.sysInfo();
```

## Native Projection versus Cypher Projection

You want Jon Snow, I give you Jon Snow (for real now) ...
```
CALL gds.pageRank.stream({
  nodeProjection: "Person",
  relationshipProjection: {
    INTERACTS: {
      type: "INTERACTS",
      orientation: "UNDIRECTED"
    }
  }	
}) YIELD nodeId, score
RETURN gds.util.asNode(nodeId).name AS name, score
ORDER BY score DESC, name ASC
LIMIT 20;
```

## Mutability

Creating a bipartite graph for houses
```
CALL gds.graph.create('house-bipartite',
    ['House','Person'],
    { BELONGS_TO: { type: 'BELONGS_TO', orientation: 'REVERSE'}});
```

How similar are the houses ... 5% is the minimum
```
CALL gds.nodeSimilarity.mutate('house-bipartite', {
    similarityCutoff: 0.05,
    mutateRelationshipType: 'SIMILAR',
    mutateProperty: 'score'
});
```

Do these communities make sense?
```
CALL gds.louvain.write('house-bipartite', { writeProperty: 'community'});
```

Show time
```
MATCH (h:House)
WITH h.community as community, count(*) as members, collect(h.name) as membernames
RETURN * ORDER BY members DESC LIMIT 10;
```
