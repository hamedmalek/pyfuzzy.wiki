this function computes fuzzy membership values using a Sigmoidal membership function.

# Syntax

y = sigmf(x,params)

# Description

y = sigmf(x,params) returns fuzzy membership values computed using the following Sigmoidal membership function:

![f1]

To specify a and c, use params.

# Example
    y = sigmf(x,[1 3]);

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=f(x,a,c)={1\over%20{1%20%2B%20{e^{-a(x-c)}}}}