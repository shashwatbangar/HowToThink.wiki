### Brief history
1. Introduced by Burton Howard in 1970.



### Problem statement




### Variety of Use Cases
1. Used in noSql databases
* To reduce disk read for keys that don't exist.



### Features and Properties
1. False positive is possible - Element not present but bloom filter says it is.
2. False negative is not-possible - Element is present but bloom filter says it's not.
3. Consumes a lot less memory compared to data-structures like hash-maps which gives definite answer.
4. Cannot delete an item from this data structure.

### Constraints and Limitations



### Tradeoff
In order to save space, we trade off false positive rate.


### References
https://www.kdnuggets.com/2016/08/gentle-introduction-bloom-filter.html

https://www.youtube.com/watch?v=V3pzxngeLqw

https://redis.com/blog/bloom-filter/
