## Brief introduction
Introduced in 1997 in an academic paper by David Karger, Eric Lehman, Tom Leighton, Rina Pinagrahy, Matthew Levine & Daniel Lewin. 

## Definition
Consistent hashing a technique of uniform data distribution in a distributed system with a fault tolerant fashion.

### Problem statement
Scaling up & down a distributed system requires a lot of computation as all the data is needed to be re-distributed among the servers.

## Origin

David Karger was researching on distributed systems in 1994. We had multiple servers and each server has a cache, keeping same data on all cache was not efficient use, so different data was kept on all caches for increasing efficiency and reducing connection to databases. This gave birth to new problem. When we keep different data in all caches and a web  page is requested by multiple clients, there are multiple caches, if data is not found in one cache , it is redirected to another cache if this keeps missing and redirecting to different caches and data is not found in any of these this is a very expensive operation. 


To solve this problem consistent hashing was introduced . 

### Variety of Use Cases
1. Peer-to-Peer Systems and Distributed Hash Tables
  * A peer-to-peer or distributed system architecture is a decentralised control architecture with multiple nodes where each nodes can be considered as a system.
  * What we do is form a distributed network in a ring or in simple word put all servers in a ring. So whenever we need to add/delete a server we pass its key through a hashing function which will now divide its key with 360 or we can take any other number & where to place the data between servers can be done with binary search.

![Screenshot 2022-12-28 at 10 11 33 AM](https://user-images.githubusercontent.com/62360781/209758569-a9efcb50-dc62-4e8a-af15-ef27c9500e43.png)


### Features and Properties
* It saves a lot of computation and cost as redistribution of data again and again will make our process slow.
* As not all the keys need to be re-distributed, less number of servers get affected when a server goes down or new server is added.

### Versions and Improvements
* Versions: N/A

### Constraints and Limitations
* Uneven distribution of data.
* Still need to move data too much.
* Comparatively costlier & slower system compared to non-distributed system.

### Outcome
When a user requests a page, it goes through a hash function which tells that the data is present on x server.
Better knowledge about how to structure, distribute or retrieve data at the large scale

### References
* [Consistent Hashing](https://github.com/shashwatbangar/HowToThink/files/10373501/consistent.hashing.pdf)
* https://medium.com/system-design-blog/consistent-hashing-b9134c8a9062#:~:text=Consistent%20hashing%20solves%20the%20problem,on%20the%20number%20of%20servers.
* https://www.cs.princeton.edu/courses/archive/spr17/cos518/docs/L15-dhts.pdf
* https://www.youtube.com/watch?v=p6wwj0ozifw
* https://arpitbhayani.me/blogs/consistent-hashing
* https://www.youtube.com/watch?v=zaRkONvyGr8

