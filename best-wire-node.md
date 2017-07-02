* Registers a and b are loaded
* 3ffff is generated ([[generating 0 and -1]])
* It is pushed onto the return stack 9 times, completely filling that (circular) stack
* An infinite unext loop reads from a and writes to b

Source: https://colorforth.github.io/b1100.htm
