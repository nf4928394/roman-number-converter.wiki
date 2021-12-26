'''
Test case 1: int = 2345

Step 1: break int into separate values for ones, tens, hund, thou

    Iter 1:
        numdict[i] = 2345 % 10 * j = 5
        hold = 2345 // 10 = 234

    Iter 2:
        numdict[i] = 234 % 10 * j = 40
        hold = 234 // 10 = 23

    Iter 3:
        numdict[i] = 23 % 10 * j = 300
        hold = 23 // 10 = 2

    Iter 4:
        numdict[i] = 2 % 10 * j = 2000
        hold = 2 // 10 = 0

    After the four iterations:
    numdict = {"ones":5, "tens":40, "hund":300, "thou":2000}

Step 2: convert the four values into their roman numeral equivalents and add it to an appending string.



'''