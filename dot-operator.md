This function computes dot product of a fuzzy set.

# Syntax
out = dot(A, B)

# Description
`out = dot(A, B)` return dot product between two fuzzy set. 
(the maximum of minimums between A and B).
in this function ,`A` and `B` are fuzzy set.

![f1]

To specify the `A` and `B` parameters, use dictionaries.

# Example

A = {1: 0.1, 2: 0.3, 4: 0.4, 9: 0.4}

B = {1: 0.1, 2: 0.9, 4: 0.4, 9: 0.3}

A.B = 0.4


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=A.B^T=Max[Min(\mu_A\(x\),\mu_B\(x\)\)]  