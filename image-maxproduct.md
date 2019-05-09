This function computes image of a fuzzy set on a fuzzy relation using max_product method. It has two inputs: a fuzzy set `A` and a fuzzy relation `R`. And returns image of `A` on `R` as output.
# Syntax
`B = image_maxproduct(R,A)`

# Description
`B = image_maxproduct(R,A)` returns fuzzy set `B` which is image of fuzzy set `A` on fuzzy relation `R` using following maxproduct function:

![f1]
# Example

`R = {(1,1):0.5, (2,1):0.9, (1,2):0.2, (2,2):0.7, (3,1):0.8, (3,2):0.3}`

`A = {1:0.3, 2:0.4, 3:1}`

`B = image_maxproduct(R,A)`





[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\tilde{B}=max_{x}\left\{\mu_{\tilde{A}}(x).\mu_{\tilde{R}}(x,y)\right\}
