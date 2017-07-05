To make a value `x` initialized to NNN that has get/set functions, you can either:

```
: set-x
    @p drop !p ;
: get-x
    @p ;
    NNN
```

or the opposite order:

```
: get-x
    @p drop @p ;
: set-x
    !p ;
    NNN
```

Note the two unused slots in the getter or setter. Extra computations can be inserted here.
