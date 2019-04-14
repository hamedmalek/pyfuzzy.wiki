This function computes fuzzy membership values using a Pi-shaped membership function.

# Syntax
y = pimf(x,params)

# Description
y = pimf(x,params) returns fuzzy membership values computed using a spline-based pi-shaped membership function. This membership function is the product of an smf functions and a zmf function, and is given by:

<img src="https://github.com/hamedmalek/pyfuzzy/blob/master/images/pimf.jpg" width="400" />


To specify the a, b, c, and d parameters, use params.

Membership values are computed for each input value in x.

# Example

    y = pimf(0.0, [1.0, 4.0, 5.0, 10.0])