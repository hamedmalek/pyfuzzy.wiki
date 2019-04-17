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

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=f(x ; a, b, c, d)=\left\{\begin{array}{cc}{0,} & {x \leq a} \\ {\frac{x-a}{b-a},} & {a \leq x \leq b} \\ {1,} & {b \leq x \leq c} \\ {\frac{d-x}{d-c},} & {c \leq x \leq d} \\ {0,} & {d \leq x}\end{array}\right\}

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=f(x;a,b,c,d)=\max\left(\min\left(\frac{x-a}{b-a},1,\frac{d-x}{d-c}\right),o\right)
