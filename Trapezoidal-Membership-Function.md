Trapezoidal membership function
This function computes fuzzy membership values using a Trapezoidal membership function.

# Syntax
y = trapmf(x, [a b c d]) 

# Description
The trapezoidal curve is a function of a vector, x, and depends on four scalar parameters a, b, c, and d, as given by

<img src="https://github.com/hamedmalek/pyfuzzy/blob/master/images/tramp.jpg" width="400" />
 
or, more compactly, by

![f2]
 
The parameters a and d locate the "feet" of the trapezoid and the parameters b and c locate the "shoulders." 

# Example
y = trapmf(x, [1 5 7 8])

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=f(x;a,b,c,d)=\left\{\begin{array}{cc}{0,}&{x\leqa}\\{ \frac{x-a}{b-a},}&{a\leqx\leqb}\\{1,}&{b\leqx\leqc}\\{\frac{d-x}{d-c},}&{c\leqx\leqd}\\{0,}&{d\leqx}\end{array}\right\}\end{equation}

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=f(x;a,b,c,d)=\max\left(\min\left(\frac{x-a}{b-a},1,\frac{d-x}{d-c}\right),o\right)
