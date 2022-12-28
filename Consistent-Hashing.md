## What is hashing?
Hashing is the process of mapping one piece of data — typically an arbitrary size object to another piece of data of fixed size, typically an integer, known as hash code or simply hash.

### Problem statement
A common way to distribute data across the servers is through hashing. In hashing we simply pass the data through a hash function which is nothing but hash key divided by no of servers or collectively called server pools.
Problem arises when a server gets crashed or down and we need to re-distribute the data according to new hash function. Suppose we had 10 unit of data and 4 servers. So we divide 10 by 4 and distribute data. What if one server goes down and we are left with 3 or what if new servers are added to meet new demands ?. Then we need to recalculate and distribute data. This is costly.

### Variety of Use Cases
1. Peer-to-Peer Systems and Distributed Hash Tables
  * A peer-to-peer or distributed system architecture is a decentralised control architecture with multiple nodes where each nodes can be considered as a system.
  * 
### Features and Properties

### Versions and Improvements

### Constraints and Limitations

### Outcome

### References
* https://medium.com/system-design-blog/consistent-hashing-b9134c8a9062#:~:text=Consistent%20hashing%20solves%20the%20problem,on%20the%20number%20of%20servers.
* https://www.cs.princeton.edu/courses/archive/spr17/cos518/docs/L15-dhts.pdf

