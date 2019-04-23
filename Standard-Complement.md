This function computes complement of a fuzzy set or relation.

# Syntax
`out = complement(U,A)`

# Description
`out = complement(U,A)` returns complement of a fuzzy set or relation `A` with membership function ![mu]. It is defined as below:

![mu1]

To specify the standard deviation, the fuzzy set or relation `A` and the reference set `U`, use dictionaries.
# Example
If `A` is a fuzzy set like 
    `A = {1:0, 2:0.2, 3:0.4, 4:0.6, 5:0.8, 6:1}`:

    out = complement(U,A);

If `A` is a fuzzy relation like `A = {(1,1):0, (1,2):0.2, (2,1):0.4, (2,2):1}`

    out = complement(U,A);

[mu1]: http://chart.apis.google.com/chart?cht=tx&chl=\mu_{\bar{A}}=1-\mu_A

[mu]: http://chart.apis.google.com/chart?cht=tx&chl=\mu_A
