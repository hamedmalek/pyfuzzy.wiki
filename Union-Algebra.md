This function calculates the fuzzy union of two sets fuzzy with helps of algebraic union operator
# Syntax
out = union_algebra(U, A, B)
# Description
**out = union_algebra(U, A, B)**: return union of fuzzy sets or relation A and B with this formula 

s(a, b) = a + b - a*b

This function has three main arguments of the dictionary type, which specifies the first argument of the reference collection and the second and third arguments of sets or input relationships. 

# Example
If A,B is a fuzzy sets like 

A = {1:0, 2:0.2, 3:0.4, 4:0.6, 5:0.8, 6:1}

B = {1:0.3, 2:0.2, 3:0, 4:0.7, 5:0.8, 6:1}

    out = union_algebra(U, A, B)