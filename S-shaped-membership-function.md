This function computes fuzzy membership values using a spline-based S-shaped membership function. You can also compute this membership function using a fismf object. For more information, see fismf Object.

This membership function is related to the zmf and pimf membership functions.

# Syntax

y = smf(x,params)

# Description

y = smf(x,params) returns fuzzy membership values computed using the spline-based S-shaped membership function given by:

f(x;a,b)=

![f1]

![f2]

![f3]

![f4]

To specify the a and b parameters, use params.

Membership values are computed for each input value in x.

#Example

y = smf(x,[1 8])

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=f(x,c,\sigma)=e^{(-\frac{(x-c)^2}{2\sigma^2})}
