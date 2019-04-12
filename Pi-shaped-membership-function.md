This function computes fuzzy membership values using a Pi-shaped membership function.

# Syntax
y = pimf(x,params)

# Description
y = pimf(x,params) returns fuzzy membership values computed using a spline-based pi-shaped membership function. This membership function is the product of an smf functions and a zmf function, and is given by:

![f1]

To specify the a, b, c, and d parameters, use params.

Membership values are computed for each input value in x.

# Example

    y = pimf(0.0, [1.0, 4.0, 5.0, 10.0])

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\[f(x;a,b,c,d)=\begin{Bmatrix}0%26x\leq%20a\\\\%202(\frac{x-a}{b-a})^2%26a\leq%20x\leq%20\frac{a%2Bb}{2}\\\\1-2(\frac{x-b}{b-a})^2%26\frac{a%2Bb}{2}\leq%20x\leq%20b\\\\1%26b\\leq%20\leq%20c\\\\1-2(\frac{x-c}{d-c})^2%26c\leq%20x\leq\frac{a%2Bb}{2}\end{Bmatrix}\]