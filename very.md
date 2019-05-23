This function computes very of a fuzzy set or relation.

# Syntax
`out = very(A)`

# Description
`out = very(A)` returns very of a fuzzy set or relation `A` with membership function ![mu]. Then very(A) would be the square of ![mu].



To specify the standard deviation, the fuzzy set or relation `A` use dictionaries.
# Example
If `A` is a fuzzy set like 
    `A = {1:0, 2:0.2, 3:0.4, 4:0.6, 5:0.8, 6:1}`:

    out = very(A);

If `A` is a fuzzy relation like `A = {(1,1):0, (1,2):0.2, (2,1):0.4, (2,2):1}`

    out = very(A);


[mu]: http://chart.apis.google.com/chart?cht=tx&chl=\mu_A
