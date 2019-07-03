fuzzy intersection or conjunction (AND)

The intersection of two fuzzy sets A and B is specified in general by a binary mapping T, which aggregates two membership functions as follows:

![f1]

A T-norm operator is a binary mapping T(.,.) with the following properties:

•	Boundary —T(0,0) = 0, T(a,1) = T(1,a) = a

•	Monotonicity —T(a,b) ≤ T(c,d) if a≤c and b≤d

•	Commutativity —T(a,b)=T(b,a)

•	Associativity —T(a,T(b,c))=T(T(a,b),c)

For example, in this case: the binary operator T represent the multiplication of µA(x) and µB(x)



# Syntax

out = intersection_product(U, A, B)



# Description

Using intersection-product returns a fuzzy set out as the result of multiplication of tow fuzzy set or relation A and B



# Example

for `A` and `B` are fuzzy set :

    A = {1:0.7, 2:0.3, 3:0.8, 4:0, 5:0.1}:

    B = {1:0.8, 2:1, 3:0.6, 4:0.6, 5:0.2}:

    out = intersection_product(U, A, B);


for `A` and `B` are fuzzy relation :

    A = {(1,1):0.3, (1,2):0.1, (2,1):0.5, (2,2):0.6}

    B = {(1,1):0.2, (1,2):0, (2,1):0.7, (2,2):0.3}

    out = intersection_product(U, A, B);


[f1]: https://chart.apis.google.com/chart?cht=tx&chl=\mu_{A_1\times%20A_2\times%20...\times%20A_n}\(X_1,\,%20X_2,\,%20...,\,%20X_n\)=min%20[\mu_{A_1}\(X_1),\,%20\mu_{A_2}\(X_2),\,%20...,\,%20\mu_{A_n}\(X_n)]

