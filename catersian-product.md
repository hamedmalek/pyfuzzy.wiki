This function calculates a Cartesian multiplication of two fuzzy sets.



# Syntax

![equation](https://chart.apis.google.com/chart?cht=tx&chl=out%20=%20cartesian(U1,%20U2,%20A,%20B,%20%22function%22))



# Description

This function has five main arguments, The first two arguments are from the list and the next two are the dictionaries. The fifth argument is also string.
The first and second arguments represent the reference sets and the third and fourth arguments represent the corresponding fuzzy sets of the reference set. The fifth argument also shows how to calculate the membership amount of each component that can receive one of the two "product" and "min" values.
The output of this function is a fuzzy relationship that is represented by the dictionary.

If the function is min:

![equation](https://chart.apis.google.com/chart?cht=tx&chl=\mu_{A_1\times%20A_2\times%20...\times%20A_n}\(X_1,%20X_2,%20...,%20X_n\)=min%20[\mu_{A_1}\(X_1\),%20\mu%20_{A_2}\(X_2\),%20...,%20\mu%20_{A_n}\(X_n\)])


If the function is product:

![equation](https://chart.apis.google.com/chart?cht=tx&chl=\mu_{A_1\times%20A_2\times%20...\times%20A_n}\(X_1,%20X_2,%20...,%20X_n\)=%20[\mu_{A_1}\(X_1\)\times%20%20\mu%20_{A_2}\(X_2\)\times%20%20...\times%20%20\mu%20_{A_n}\(X_n\)])



# Example

for `A` and `B` are fuzzy set :

    A = {1:0.5, 2:1, 3:0.6}

    B = {1:1, 2:0.6}

    Cartesian(U1, U2 A, B, "min") = {(1,1):min(0.5,1), (2,1):min(1,1), (3,1):min(0.6,1), (1,2):min(0.5,0.6), 
    (2,2):min(1,0.6), (3,2):min(0.6,0.6)} = {(1,1):0.5, (2,1):1, (3,1):0.6, (1,2):0.5, (2,2):0.6, (3,2),0.6}
 


