This function computes union max of a fuzzy set or relation.

# Syntax
out = union_max(U, A, B)

# Description
`out = union_max(U, A, B)` return union between two fuzzy sets or relation with `max` operator. 
in this function `U` is reference set , `A` and `B` are fuzzy set or relation .

To specify the `U`, `A` and `B` parameters, use dictionaries.
# Example
if `A` and `B` are fuzzy set :
 
    A = {1:0, 2:0.2, 3:0.4, 4:0.6, 5:0.8, 6:1}:

    B = {1:0.3, 2:0, 3:0.1, 4:0.2, 5:0.5, 6:0}:

    out = union_max(U, A, B);

If `A` and `B` are fuzzy relation :

    A = {(1,1):0, (1,2):0.2, (2,1):0.4, (2,2):1}

    B = {(1,1):0.1, (1,2):0.5, (2,1):0, (2,2):0.5}

    out = union_max(U, A, B);

