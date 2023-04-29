## Definition
MapReduce is a programming model that is specially designed to process & generate large data sets. This works in two steps. Map & Reduce. Mapping steps splits the data between parallel processing tasks & Reduce then finally aggregate all the data to provide meaningful result set.

## Problem statement
Processing raw data such as documents, web request logs requires a lot computation. The issue arises when we think of how to parallelize the computation, distribute the data, and handle failures. This requires a large amount of complex code to handle these complications.

## Origin
Jeffery Dean and Sanjay Ghemawat (two engineer of Google) introduced this model in 2004. This model was inspired by two common functional programming concepts - Map & Reduce. Earlier, MapReduce was goto solution for Google to store data in HFDS (Hadoop Distributed File System).

## Journey
MapReduce came into existence when Dean & Ghemawat & other fellow Googlers were developing large amount of special-purpose algorithms to process large data sets. They realized most of their computations involved applying a map operation to each logical “record” in our input in order to compute a set of intermediate key/value pairs, and then applying a reduce operation to all the values that shared the same key, in order to combine the derived data appropriately.

## Use cases
To index web-pages: When we query something on internet, we get some results in return which are most relevant to our query. In background, the backend system understands the queries and out of 2 

## Constraints & limitations


## Outcome


## References
[MapReduce](https://github.com/shashwatbangar/HowToThink/files/11349814/mapreduce-osdi04.pdf)
