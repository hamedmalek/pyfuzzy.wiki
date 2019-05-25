This function computes the composition of fuzzy relation with maximum and product operators on Membership value of relations elements.

# Syntax
`RoS= Compos_MaxProduct(R,S) `

# Description
Let `R ` be a relation that relates elements from universe `X `to universe `Y `, and let `S ` be a relation that relates elements from universe `Y ` to universe `Z `. The inputs of function are two relations that are defined as dictionary and the output is their composition that is dictionary.  relation between `X ` and `Z ` can be calculated as follows:

![f1]


# Example

If `R` and `S` are fuzzy relation :

`R={(1,1):0.2, (1,2):0.1, (2,1):0.6, (2,2):0.8} `

`S={(1,1):0.5, (1,2):0.7, (1,3):0.6, (2,1):0.4, (2,2):0.8, (2,3):0.3} `

Regarding these inputs, `RoS ` as the output of our function would be:

`RoS={(1,1):0.1, (1,2):0.14, (1,3):0.12, (2,1):0.32, (2,2):0.64, (2,3):0.36} `


[f1]:http://chart.apis.google.com/chart?cht=tx&chl=\tilde{B}%20=max_{y\in{Y}}\left%20\{%20\mu_{\tilde{R}}(x,y).\mu_{\tilde{S}}(y,z)\%20\right%20\}
