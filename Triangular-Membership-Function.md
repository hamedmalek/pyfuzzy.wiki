This function computes fuzzy membership values using a Triangular Membership Function.

# Syntax
y = trimf(x,params)

# Description
y = trimf(x,params) returns fuzzy membership values computed using the following Triangular Membership Function:

<img src="https://github.com/hamedmalek/pyfuzzy/blob/master/images/trimf.PNG" width="200" />

To specify the standard dividing parametres, a, b and c for the Triangular function, use params.

# Example
    y = trimf (x,[2, 5, 8]);

