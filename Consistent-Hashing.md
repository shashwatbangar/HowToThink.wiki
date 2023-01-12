## Brief introduction
Introduced in 1997 in an academic paper by David Karger, Eric Lehman, Tom Leighton, Rina Pinagrahy, Matthew Levine & Daniel Lewin. 

## What is hashing?
Hashing technique is used to distribute the data evenly across a system. Hashing assigns all the elements a unique key. The hash table uses this key to access the data in the list. Hash table stores the data in a key-value pair.

## What is consistent-hashing?
Consistent hashing a technique of uniform data distribution in a distributed system with a fault tolerant fashion.

### Problem statement
Consistent hashing is required to minimize the amount of work needed in the cluster whenever there is a ring change

During the phase of collision detection and correction in 1995, this problem was also getting solved in backend. As the internet usage was increasing at rapid rate, more and more load was on servers. To deal with this they were using "Proxy Caches" that is cache all the hot web pages, frequently requested. But this was useful if all user share same likes. As more users gets added, they share different interests and caching all the requests simultaneously was a pain. So " Radhika Malpani" tried solving this by making group of caches function as one. When a user requests a page, send it to a cache, if page found on this, return to user else send to other caches.

With simple hashing, when a new server is added/deleted, almost all the keys need to be remapped.

So the problem statement here is not load balancing, it is adding & removing servers.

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

