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

# Example

y = smf(x,[1 8])

[f1]:http://chart.apis.google.com/chart?cht=tx&chl=0%20if%20(x\leq%20a)

[f2]:http://chart.apis.google.com/chart?cht=tx&chl=2{{\frac{x-a}{b-a}}^{2}}if(a\leq%20x\leq%20{\frac{b+a}{2}}%20)

[f3]:http://chart.apis.google.com/chart?cht=tx&chl=1-2{{\frac{x-b}{b-a}}^{2}}if({\frac{a+b}{2}}\leq%20x\leq%20b%20)

[f4]:http://chart.apis.google.com/chart?cht=tx&chl=1%20if%20(x\geq%20b)