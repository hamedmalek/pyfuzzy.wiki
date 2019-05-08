This function compute defuzzify membership function .

# Syntax
lamda_cut(U, A, type)

# Description
The result set is a crisp set called the lambda (λ)-cut (or alpha-cut) set of a fuzzy set , where:

![f1]

it is a crisp set derived from its parent fuzzy set.

lamda_cut(U, A, type) return two different style of crisp set. Where U is a dictionary of fuzzy set and A is  λ on the interval [0 1]  and The variable type can be one of the following:
”crisp”__ return a list of the elements that have value greater than lambda_cut.
”boolean”__ return a list that have 1 for elements greater than lambda_cut and have 0 for elements less than lambda_cut. 

# Example
    C={0:0.3,1:0.8,2:0.7,3:0.1}
    lamda_cut(C,0.2,”crisp”)
    lamda_cut(C,0.2,”boolean”)

[f1]:http://chart.apis.google.com/chart?cht=tx&chl=A_\lambda=\{x\mid%20\mu_A(X)\geq\lambda\}


