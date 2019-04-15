This function computes fuzzy membership values using a Triangular Membership Function.

# Syntax
y = trimf(x,params)

# Description
y = trimf(x,params) returns fuzzy membership values computed using the following Triangular Membership Function:

![f1]

To specify the standard deviation, σ, and mean, c, for the Gaussian function, use params.

# Example
    y = trimf (x,[2 5]);

[f1]: ![](images/trimf.PNG)
