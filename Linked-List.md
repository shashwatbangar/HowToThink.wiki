## Definition
A linked list is a linear data structure, in which the elements are not stored at contiguous memory locations.

## Problem statement
When we need to store continuous elements (5,4,3,2,1) but we only have smaller slots of 3 and 2 available so we cannot store these elements in the desired order.

Problem revolves around a program whose storage requirements cannot be specified in advance. The relationship between elements of data are reconstructed during the program's operation. New associations must be represented and old ones must be deleted. The problem solving procedure will be modified frequently as program is developed and tested.

## Origin
When Hans Peter faced the same problem of unable to store data continuously in memory, he introduced concept of Linked List in 1955.

Later when Alan Newell and team were working with IPL in IBM corporation, they faced the same issue. The relationship between data needed to be re-constructed again and again and using Array for that was making it complex. So in 1956 Herbert Simon, Alan Newell, and Cliff Shaw practically implemented Linked-List at RAND corporation. Its original purpose was as a core data structure in their IPL language for Artificial Intelligence.

Information Processing Language or IPL is a symbol & list manipulating language implemented on IBM 650, 704 & 709.


## Use cases
* Trees/Graphs: The underlying concept behind Trees & Graphs are Linked-Lists.
* Previous and next page in a web browser – We can access the previous and next URL searched in a web browser by pressing the back and next buttons since they are linked as a linked list.
* Music Player – Songs in the music player are linked to the previous and next songs. So you can play songs either from starting or ending of the list.

## Constraints & limitations
* Memory usage: More memory is required in the linked list as compared to an array. Because in a linked list, a pointer is also required to store the address of the next element and it requires extra memory for itself.
* Traversal: In a Linked list traversal is more time-consuming as compared to an array. Direct access to an element is not possible in a linked list as in an array by index.
* Reverse Traversing: In a singly linked list reverse traversing is not possible, but in the case of a doubly-linked list.

## Outcome
* Better knowledge of dynamic memory allocation.
* How to efficiently use memory.
* Scalability of a data structure.

## References
* [InformationProcessingLanguage](https://github.com/shashwatbangar/HowToThink/files/10426952/InformationProcessingLanguage.pdf)
* https://www.geeksforgeeks.org/advantages-and-disadvantages-of-linked-list/



