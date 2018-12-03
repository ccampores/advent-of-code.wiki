## Solution algorithm
### Part 1
* Read input text file that has one number (with sign) for each line
* Algebric sum of all numbers read 

### Part 2
* Use the same input file, save content (lines) in memory to iterate continuously on them
* Keep a global sum and a set with the sums already seen
* For each line add the number read to the sum and see if the result has been already seen. If yes, stop and return it, otherwise continue to read the lines.

## Things learned
1. Read from file (methods used)
    * File(filename).readLines(): returns the file content as List<String>
    * File(filename).useLines{ }: opens the file, exposes the content as Sequence<String>, closes the file and returns the value returned by the block.
2. it: implicit name of a single parameter in lambdas, no need for the "(param) ->" part. Even though, in case of nested lambdas, having different parameters all named "it" can be confusing. 
3. fold() vs reduce() on collections: 
    * fold(start) { sum, el -> sum + el } fold takes initial value (start) for the accumulator
    * reduce() { sum, el -> sum + el } reduce starts from first element of collection as accumulator
4. Nice reminder: String.toInt() handles also +/- 
5. Mutable vs Immutable collections: Java collections in Kotlin are Mutable (because they define add(), remove() etc...)