**Context**: The Neo4j Browser is a UI **client** application for the Neo4j database. This document will assume you did a [Setup Neo4j Enterprise on Linux (4.2)](https://github.com/tomgeudens/practical-neo4j/wiki/Setting-up-Neo4j-Enterprise-Edition-Linux) or a [Setup Neo4j Enterprise on Mac (4.2)](https://github.com/tomgeudens/practical-neo4j/wiki/Setting-up-Neo4j-Enterprise-Edition-Mac) or a [Setup Neo4j Enterprise on Windows (4.2)](https://github.com/tomgeudens/practical-neo4j/wiki/Setting-up-Neo4j-Enterprise-Edition-Windows) and have the instance running.

To verify this ... you should have a shell/terminal/powershell window open where you started the database and where the final lines shown look like this (date and time will differ) ...
```
2021-05-31 03:16:36.913+0000 INFO  Remote interface available at http://localhost:7474/
2021-05-31 03:16:36.914+0000 INFO  Started.
```

**Last Update**: 2021/05/31 - initial document

## One - Fire up the webbrowser

The following recent **updated** (always update your webrowser) webbrowsers are acceptable
* Firefox
* Chrome
* Microsoft Edge
* Opera GX Browser

If you are still on Internet Explorer and your admin team keeps saying that's perfectly fine and secure, you have my deepest sympathies but you might want to tell them that not even Microsoft itself believes that ...

> Microsoft security chief: IE is **not** a browser, so stop using it as your default

Just saying ... and it's also unlikely you'll be able to do a lot of what follows.

The url you have to browse to is already shown above ... but for good measure
```
http://localhost:7474/
```
and if all goes well, welcome to the **Neo4j Browser** application!

## Two - Connection


