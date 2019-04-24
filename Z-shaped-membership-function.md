This function computes fuzzy membership values using a spline-based Z-shaped membership function.

# Syntax

y = zmf(x,params)

# Description

y = zmf(x,params) returns fuzzy membership values computed using the spline-based Z-shaped membership function given by:

![1 if  x\leq a]

To specify the a and b parameters, use params.

Membership values are computed for each input value in x.

# Example

y = zmf(x,[3 7])

