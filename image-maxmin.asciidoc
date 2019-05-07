This function computes image of a fuzzy set on a fuzzy relation. It takes two arguments: a fuzzy relation `R` and a fuzzy set `A` which image should be projected into `R`. 

# Syntax
`B = image_maxmin(R,A)`

# Description
`B = image_maxmin(R,A)` returns a fuzzy set which is the image of `A` projected on fuzzy relation `R` using the following maxmin function:

![f1]

# Example
    R = {(1,1):0.3, (1,2):0.7, (2,1):0, (2,2):0.8, (3,1):1, (3,2):0.4}
    A = {1:0.1, 2:0.2, 3:1}
    B = image_maxmin(R,A)

Regarding these inputs, B as the output of our function would be:

    B = {1:1, 2:0.4}

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=B=\max_{x\in X}\left\{\min\left {\mu_{A}\left(x\right),\mu_{R}\left(x,y\right)\right\}\right\}