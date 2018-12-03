## Part 1
* Read input text file that has one number (with sign) for each line
* Algebric sum of all numbers read 

## Part 2
* Use the same input file, save content (lines) in memory to iterate continuously on them
* Keep a global sum and a set with the sums already seen
* For each line add the number read to the sum and see if the result has been already seen. If yes, stop and return it, otherwise continue to read the lines.

### Things learned
1. Read from file
* readLines: return the file content as List<String> -> use with caution/don't use if file is huge
* useLines: opens the file, exposes the content as Sequence<String>, closes the file