# Cartesian product
This function calculates a Cartesian multiplication of two fuzzy sets. This function has five main arguments, The first two arguments are from the list and the next two are the dictionaries. The fifth argument is also string.
The first and second arguments represent the reference sets and the third and fourth arguments represent the corresponding fuzzy sets of the reference set. The fifth argument also shows how to calculate the membership amount of each component that can receive one of the two "product" and "min" values.
The output of this function is a fuzzy relationship that is represented by the dictionary.
out = cartesian(U1, U2, A, B, “function”)

![equation](https://chart.apis.google.com/chart?cht=tx&chl=\mu_{A_1\times%20A_2\times%20...\times%20A_n}\(X_1,%20X_2,%20...,%20X_n\)=min%20[\mu_{A_1}\(X_1\),%20\mu%20_{A_2}\(X_2\),%20...,%20\mu%20_{A_n}\(X_n\)])



# Example
A={3:0.5, 5:1, 7:0.6}

B={3:1, 5:0.6}

A x B={[(3,3),min(0.5,1)],[(5,3),min(1,1)],[(7,3),min(0.6,1)],[(3,5),min(0.5,0.6)],[(5,5),min(1,0.6)],[(7,5),min(0.6,0.6)]} = {[(3,3),0.5], [(5,3),1], [(7,3),0.6], [(3,5),0.5], [(5,5),0.6], [(7,5),0.6]}

