This function computes fuzzy membership values using a spline-based Z-shaped membership function.

# Syntax

y = zmf(x,params)

# Description

y = zmf(x,params) returns fuzzy membership values computed using the spline-based Z-shaped membership function given by:

![f1]

![f2]

![f3]

![f4]

To specify the a and b parameters, use params.

Membership values are computed for each input value in x.

# Example

y = zmf(x,[3 7])

[f1]:http://chart.apis.google.com/chart?cht=tx&chl=zmf(x,a,b)=1%20if%20x\leq%20a

[f2]:http://chart.apis.google.com/chart?cht=tx&chl=zmf(x,a,b)=1-{2{({\frac{x-a}{b-a})}^{2}}}%20if(a\leq%20x\leq%20\frac{b+a}{2})

[f3]:http://chart.apis.google.com/chart?cht=tx&chl=zmf(x,a,b)={2{({\frac{x-b}{b-a})}^{2}}}%20if({\frac{a+b}{2}}\leq%20x\leq%20b)

[f4]:http://chart.apis.google.com/chart?cht=tx&chl=zmf(x,a,b)=0%20if(x\geq%20b)