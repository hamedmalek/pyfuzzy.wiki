The generalized bell shaped membership function (Gbellmf) is a symmetrical shape similar to a bell with a triangular curve,triangular membership function (Trimf) is the simplest shape among others.it is defined by three parameters for defining for three points:a and c for feet,and b for the tip of the curve. 
# Syntax
y=gbellmf(x, params)
# Description
y=gbellmf(X, PARAMS) returns a matrix which is the generalized bell
   membership function evaluated at X. PARAMS is a 3-element vector
   that determines the shape and position of this membership function.
   Specifically, the formula for this membership function is:


![f1]

# Example
    y= gbellmf(x,[2 5 6])
[f1]: http://chart.apis.google.com/chart?cht=tx&chl=gbellmf(x,a,b,c)={1\over%20{1%20%2B%20{{\left[\frac{x-c}{a}\right]^{2d}}}}