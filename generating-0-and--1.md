Loading a literal takes 5 slots - one for the @p and four for the literal itself.
Instead this 3-slot sequence leaves `0` on the stack:

    dup dup or

If you don't care about previous stack contents, then the sequence can be:

    dup or

And to load `-1` onto the data stack, append a `-` instruction:

    dup or -


Source: https://colorforth.github.io/inst.htm
