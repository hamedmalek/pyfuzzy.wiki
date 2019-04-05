This function computes fuzzy membership values using a Gaussian membership function.

# Syntax
y = gaussmf(x,params)

# Description
y = gaussmf(x,params) returns fuzzy membership values computed using the following Gaussian membership function:

![f1]

To specify the standard deviation, σ, and mean, c, for the Gaussian function, use params.

# Example
    y = gaussmf(x,[2 5]);

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=f(x,c,\sigma)=e^{(-\frac{(x-c)^2}{2\sigma^2})}
