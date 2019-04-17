Trapezoidal membership function
This function computes fuzzy membership values using a Trapezoidal membership function.

# Syntax
y = trapmf(x, [a b c d]) 

# Description
The trapezoidal curve is a function of a vector, x, and depends on four scalar parameters a, b, c, and d, as given by

![f1]
 
or, more compactly, by

![f2]
 
The parameters a and d locate the "feet" of the trapezoid and the parameters b and c locate the "shoulders." 

# Example
y = trapmf(x, [1 5 7 8])

[f1]:http://chart.apis.google.com/chart?cht=tx&chl=f(x;a,b,c,d)=\\left{0,\hspace[]{10}x\\leq{a}\vspace[]{15}\\\\{\frac{x-a}{b-a},\hspace[]{20}a\\leq{x}\\leq{b}}\vspace[]{0}\\\\{1,\hspace[]{0}b\\leq{x}\\leq{c}}\vspace[]{0}\\\\{\frac{d-x}{d-c},c\\leq{x}\\leq{d}}\\\\{0,d\\leq{x}}\right\}

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=f(x;a,b,c,d)=\max\left(\min\left(\frac{x-a}{b-a},1,\frac{d-x}{d-c}\right),o\right)
