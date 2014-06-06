With a small integer in T, you can route to one of several handler routines like this:

      call case
      jump handle0
      jump handle1
      jump handle2
      jump handle3
      jump handle4

    : case
      pop + push ;

The word `case` adds T to the return address.

Note that the table entries can be any code, not necesarily jumps. So a 4-function calculator might be:

      call case
      . + ;         \ add
      jump subtract
      jump multiply
      jump divide
