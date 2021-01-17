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
