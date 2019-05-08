This function compute defuzzification on a fuzzy set using _Small Of Maximum_ (**SOM**) method.


# Syntax
`mem = defuzz_som(m)`

 input argument `m` is a fuzzy set with `dictionary` type.

# Description
`mem = defuzz_som(m)`  returns the smallest member among all members with the maximum membership in `m` .

# Example
    m = {1:0.4, 2:0.8, 3:0.4, 4:0.6, 5:0.8, 6:0.8, 7:0.3, 8:0.1, 9:0}
    mem = defuzz_som(m)
    
Output :

    mem = 2

**other example**

    m = {1:0.2, 2:0.4, 3:1.0, 4:1.0, 5:1.0, 6:1.0, 7:1.0, 8:0.4, 9:0.2}
    mem = defuzz_som(m)

Output :

    mem = 3
