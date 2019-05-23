This function computes the cross product of two fuzzy sets.

# Syntax
y = cross(mf1,mf2)

# Description
cross(mf1,mf2) returns the cross product of two input fuzzy sets mf1 and mf2. To specify mf1 and mf2 parameters dictionaries are used.
This function is defined as bellow:

![f1]




# Example
    mf1 = {1: 0.5, 2: 0.1, 3: 0.5, 4: 0.9}
    mf2 = {1: 0.2, 2: 0.3, 3: 0.8, 4: 0.7}
    y = cross(mf1,mf2);


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=mf1\otimes%20mf2^T=Min[Max(\mu_{\text{mf1}}\(x\),\mu_{\text{mf2}}\(x\)\)]