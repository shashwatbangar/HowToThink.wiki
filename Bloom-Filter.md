## Definition
A bloom filter is a probabilistic data structure that is based on hashing. It is extremely space efficient and is typically used to add elements to a set and test if an element is in a set.

## Origin & brief introduction
1. Introduced by Burton Howard Bloom in 1970 through a research paper - "Space/Time tradeoff in Hash Coding with Allowable Errors".
* Burton H Bloom attended MIT in 1963 to at least 1965 and studied topics in AI and numerical methods. He is an MIT Mathematics Graduate alumnus (class of 1966), but did not complete a degree by 1966 he had moved to the Computer Corporation of America in Cambridge, MA. By 1969, Burton Bloom was employed by the Computer Usage Company in Newton Upper Falls, MA, with work in the field of databases Here he developed and published the famous data structure that later became coined the "Bloom Filter".

2. Bloom Filter is a bit array of N bits, where N is the size of the bit array.


## Problem statement
Testing a series of messages one-by-one for membership in a given set of messages.


## Variety of Use Cases
### 1. Used in noSql databases
* to reduce disk read for keys that don't exist.

### 2. Used by CDN (Content delivery network)
* to prevent caching one hit wonders
* these are pages that are only requested once.

### 3. Used by browsers
* to detect malicious URLs.

### 4. Used by apps like Facebook
* to show your favourites.

### 5. Used in password testing
* to check if a password is strong or not by passing through bloom filter
* check if password contains numerics, special characters etc etc


## Features and Properties
1. False positive is possible - Element not present but bloom filter says it is.
2. False negative is not-possible - Element is present but bloom filter says it's not.
3. Consumes a lot less memory compared to data-structures like hash-maps which gives definite answer.
4. Cannot delete an item from this data structure.

## Constraints and Limitations
1. No definite results.
2. Hash collisions.
3. Practically can only be used to query data. This limits a data structure as in other data structures we can add, update & delete.

## Tradeoff
In order to save space, we trade off false positive rate.


## References
https://www.kdnuggets.com/2016/08/gentle-introduction-bloom-filter.html

https://www.youtube.com/watch?v=V3pzxngeLqw

https://redis.com/blog/bloom-filter/

https://www.youtube.com/watch?v=bgzUdBVr5tE

[Space/Time Trade-offs in Hash Coding with Allowable Errors](https://github.com/shashwatbangar/HowToThink/files/10357251/BloomFilter.pdf)
