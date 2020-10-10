
Graph datasets are proliferating nowadays, due to their ability to capture and allow for the analysis of complex relations among objects, by modelling entities with nodes and their relations/interactions with edges. Graphs have thus been used, with great success, in a wide variety of application areas, from chemical and bioinformatics datasets to social networks. Central to graph analytics is the ability to locate patterns in dataset graphs. 

Informally, given a _**query (pattern) graph g**_, the system is called to return the set of dataset graphs that contain _**g (subgraph query)**_ or are contained in _**g (supergraph query)**_, aptly named the answer set of g. 
Unfortunately, these operations can be very costly, as they entail the NP-Complete problem of subgraph isomorphism and even the popular algorithms are known to be computationally expensive.

In this day and age when memory and processing power can be constraints for web applications with high load, fast data retrieval in almost real time is the need of the hour. 
Given the availability of sophisticated algorithms for graph traversal and softwares that enable developers to develop intelligent querying around data using open source APIs such as GraphQL, the need of the hour is a way to index the data contained in the graphs as well as the relationships between nodes in the graph.

Graph Cache draws inspiration from Graph Database systems like Neo4J to allow developers to cache data that can intuitively be stored in a relational hierarchy. 
The idea for building the graph caching structure is so that application developers are given the flexibility to store data in Graphs and then store the Graphs or information around the graphs in any manner they see fit to allow them to retrieve subtree data in real time from the Caching structure in O(1) (Near real time) .
Also, a graph structure allows applications to maintain temporal aspects around the data. This is especially useful for maintaining recent historical information as snapshots in vertices of the graph so that non archived recent historical data is readily available in memory to be retrieved in real time.