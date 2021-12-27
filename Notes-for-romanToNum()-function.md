## Purpose of this function: 
Receives a Roman Numeral (in string format), converts it to a regular number, and returns said number.
 
## Features:
* Hash map that holds individual Roman letters and their equivalent numerical values.
* For loop that traverses the length of the received string and sums the value of each Roman letter in the received string.
* When a letter of lesser value comes before one of greater value (such as with IV = 4), the value of the first letter is made negative to account for this.

## Current version of function:


    def romanToNum(str):
        map = {"I":1, "V":5, "X":10, "L":50, "C":100, "D":500, "M":1000} # Hash map used to calculate numerical values for Roman letters.
        val = 0 # Used to store the ongoing total.
        for i in range(len(str)):
            if i + 1 < len(str) and map[str[i]] < map[str[i+1]]:
                val -= map[srt[i]]
            else:
                val += map[srt[i]]
        return val


## Test cases:

### Test case 1

Let `str` be `"XIV"` (14).

For loop iteration 1:

1. `i = 0`
2. `i + 1 < len(str)` is true because 1 is less than 3. `map[str[i]] < map[str[i+1]]` is false because 10 is not less than 1.
3. Therefore, `val = 10` because 0 + 10 = 10.

For loop iteration 2:
1. `i = 1`
2. `i + 1 < len(str)` is true because 2 is less than 3. `map[str[i]] < map[str[i+1]]` is true because 1 is less than 5.
3. Therefore, `val = 9` because 10 - 1 = 9.

For loop iteration 3:
1. `i = 2`
2. `i + 1 < len(str)` is false because 3 is not less than 3. The second condition of the `if` statement is not checked.
3. Therefore, `val = 14` because 9 + 5 = 14.

The value `val = 14` is returned.
