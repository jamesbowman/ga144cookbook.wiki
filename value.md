To make a value `x` initialized to 7 that has get/set functions:

```
: set-x
    @p drop !p ;
: get-x
    @p ;
    0
```
