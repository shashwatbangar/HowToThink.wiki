## Definition
MapReduce is a programming model that is specially designed to process & generate large data sets. This works in two steps. Map & Reduce. Mapping steps splits the data between parallel processing tasks & Reduce then finally aggregate all the data to provide meaningful result set.

## Problem statement
Processing raw data such as documents, web request logs requires a lot computation. The issue arises when we think of how to parallelize the computation, distribute the data, and handle failures. This requires a large amount of complex code to handle these complications.

## Origin
Jeffery Dean and Sanjay Ghemawat (two engineer of Google) introduced this model in 2004. This model was inspired by two common functional programming concepts - Map & Reduce. Earlier, MapReduce was goto solution for Google to store data in HFDS (Hadoop Distributed File System).

## Journey
MapReduce came into existence when Dean & Ghemawat & other fellow Googlers were developing large amount of special-purpose algorithms to process large data sets. They realized most of their computations involved applying a map operation to each logical “record” in our input in order to compute a set of intermediate key/value pairs, and then applying a reduce operation to all the values that shared the same key, in order to combine the derived data appropriately.

## Use cases
* Large Scale indexing: When we query something on internet, we get some results in return which are most relevant to our query. In background, the backend system understands the queries and out of thousands of related web pages stored in database, MapReduce helps to find most relevant search results.

### Features and Properties
* It saves a lot of computation and cost as redistribution of data again and again will make our process slow.
* As not all the keys need to be re-distributed, less number of servers get affected when a server goes down or new server is added.

### Versions and Improvements
* The first version of MapReduce library was written in February 2003. Later in August of 2003, significant enhancements were made including locality optimization, dynamic load balancing of task execution across worker machines, etc.


## Constraints & limitations
* MapReduce lacks Direct Acyclic Graph processing that it's alternatives DataBricks data engine has.
* As MapReduce is mainly based on Java, it has language barriers.


## Outcome
MapReduce provides a simplified model to scale data processing over multiple computing nodes or clusters.

## References
[MapReduce: Simplified Data Processing on Large Clusters](https://github.com/shashwatbangar/HowToThink/files/11349814/mapreduce-osdi04.pdf)

[MapReduce: Explained by databricks](https://www.databricks.com/glossary/mapreduce)
