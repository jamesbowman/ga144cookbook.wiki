To make an N entry lookup:

      call lookup
        A
        B
        C
        ...
    lookup:
      pop + a!
      @

For a single table, put the data at 0:

    : ram
        A
        B
        C
        ...

and access it with:

       a! @
      
