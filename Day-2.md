## Solution algorithm
### Part 1
* Read the file content, each line is a string (only ['a'-'z'])
* Keep variables for 2 and 3 times global (for all the strings in the file) occurrences
* For each line, count occurrences of each letter (keep a hashmap) and find if there are letters occurring exactly twice and/or three times. If yes, update the respective counters.
* Return checksum = twice*thrice

### Part 2


## Things learned
1. var (a, b) = 0 to 0 creates a Pair<Int, Int> (infix notation equivalent to var (a, b) = Pair(0, 0))
2. [] index access operator, translates to get()/set() (i.e. usable also in maps)
3. elvis operator (?:): if the expression to the left is not null, the elvis operator returns it, otherwise it returns the expression to the right.