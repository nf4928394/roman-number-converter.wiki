## Purpose of this function: 
Receives an integer, converts it to a Roman numeral and returns said numeral.
 
## Features:
* Dictionary that holds numbers and their equivalent Roman letter(s).
* For loop that split the integer into its ones, tens, hundreds, and thousands components.
* For loop that adds letters to a pre-existing, empty string to create the Roman numeral. 

## Current version of function:


    def numToRoman(int):
	roman = ""
	map2 = {1:"I", 2:"II", 3:"III", 4:"IV", 5:"V", 6:"VI", 7:"VII", 8:"VIII", 9:"IX", 10:"X", 20:"XX", 30:"XXX", 40:"XL", 50:"L", 60:"LX", 70:"LXX", 80:"LXXX", 90:"XC",
	100:"C", 200:"CC", 300:"CCC", 400:"CD", 500:"D", 600:"DC", 700:"DCC", 800:"DCCC", 900:"CM", 1000:"M", 2000:"MM", 3000:"MMM"}
	tenslist = [1, 10, 100, 1000]
	numlist = []

	for i in tenslist: # Breaks int_hold into separate values for ones, tens, hundreds, and thousands place. Stores in numdict.
		numlist.append(int % 10 * i)
		int //= 10

	for j in numlist: # Appends Roman numerals to the string 'roman' based on the values stored in numdict and the four hash maps above.
		if j != 0:
			roman = map2[j] + roman
	return roman


## Test cases:

### Test case 1

Let `int` be `1025` (MXXV).

For loop 1: 

--Iteration 1:

1. `i = 0`, `int = 1025`
2. The value `5` is appended to `numlist` because `1025 % 10 * 1 == 5`.
3. `int` becomes `102` because `1025 // 10 == 102`.

--Iteration 2:
1. `i = 10`, `int = 102`
2. The value `20` is appended to `numlist` because `102 % 10 * 10 == 20`.
3. `int` becomes `10` because `1025 // 10 == 10`.

--Iteration 3:
1. `i = 100`, `int = 10`
2. The value `0` is appended to `numlist` because `10 % 10 * 100 == 0`.
3. `int` becomes `1` because `10 // 10 == 1`.

--Iteration 4:
1. `i = 1000`, `int = 1`
2. The value `1000` is appended to `numlist` because `1 % 10 * 1000 == 1000`.
3. `int` becomes `0` because `1 // 10 == 0`.

`numlist` contains the values `(5, 20, 0, 1000)`.

For loop 2:

--Iteration 1:
1. `j = 5`, `map2[5] = "V"`
2. `roman` becomes `"V"` because `"V" + "" = "V"`.

--Iteration 2:
1. `j = 20`, `map2[5] = "XX"`
2. `roman` becomes `"XXV"` because `"XX" + "V" = "XXV"`.

--Iteration 3:
1. `j = 0`. This iteration ends because `j != 0` is a false statement.

--Iteration 4:
1. `j = 1000`, `map2[1000] = "M"`
2. `roman` becomes `"MXXV"` because `"M" + "XXV" = "MXXV"`.

The string `"MXXV"` is returned.