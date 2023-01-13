## Definition
Edit distance is a way of quantifying how different two strings are from one another by counting the minimum number of operations required to transform one string into the other.

## Problem statement
Whenever user searches something on internet, happens there are spelling errors or grammatical mistakes which can affect search results and overall user experience.

## Origin
Vladimir Levenshtein was a Russian Scientist?researcher who introduced concept of Edit Distance or Levenshtein Distance on 2nd January 1965 (Russian). On 4th of January its English translated version was published for which he received IEEE Richard W. Hamming Medal.

The IEEE Richard W. Hamming Medal is presented annually to up to three persons, for outstanding achievements in information sciences, information systems and information technology.

## Journey
Edit distance came into existence when Levenshtein was working on error detection and correction in binary codes. He narrated that if we can correct a binary code of N bits with some error correction technique like hamming code, we can apply similar concept to arbitary words and find out minimum number of moves we need to convert a word X to another word Y by choosing which operation (deletion, replacement or insertion) takes less operation to obtain desired result from current results. 

This can be usually solved by a greedy recursive approach or a dividing sub-problems approach. 

## Use cases
#### Molecular Biology

Used to compute a distance between DNA sequences (strings over {A,C,G,T}, or protein sequences (over an alphabet of 20 amino acids), for various purposes

#### Spelling Correction

If a text contains a word, w, that is not in the dictionary, a `close' word, i.e. one with a small edit distance to w, may be suggested as a correction.

#### Auto-complete

If a text contains a word which is almost close to a complete word, this technique can be used to automatically suggest the user that word.

## Constraints & limitations
A general time complexity of finding an edit distance is O(n^2)

The corrected results or suggestion using this technique are not always correct

## Outcome
This concept is useful & can be used in our apps too. Like if a user is searching through thousands of saved mappings in a system, we can suggest him a mapping name based on auto-complete.

## References
[Levenshtein Distance 1966](https://github.com/shashwatbangar/HowToThink/files/10401055/Levenshtein1966a.pdf)

https://en.wikipedia.org/wiki/Edit_distance

https://en.wikipedia.org/wiki/Levenshtein_distance

