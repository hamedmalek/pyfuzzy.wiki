This function computes the composition of fuzzy relation.

# Syntax
`RoS= Compos_MaxMin(R,S) `

# Description
Let `R ` be a relation that relates elements from universe `X `to universe `Y `, and let `S ` be a relation that relates elements from universe `Y ` to universe `Z `. relation between `X ` and `Z ` can be calculated as follows:

![f1]

# Example

If `R` and `S` are fuzzy relation :

`R={(1,1):0.7, (1,2):0.3, (2,1):0.8, (2,2):0.4} `

`S={(1,1):0.9, (1,2):0.6, (1,3):0.2, (2,1):0.1, (2,2):0.7, (2,3):0.5} `

Regarding these inputs, `RoS ` as the output of our function would be:

`RoS={(1,1):0.7, (1,2):0.6, (1,3):0.5, (2,1):0.8, (2,2):0.6, (2,3):0.4} `


[f1]:http://chart.apis.google.com/chart?cht=tx&chl=\tilde{B}=max_{y\in{Y}}\left{\min\left{\mu_{\tilde{R}}(x,y),\mu_{\tilde{S}}(y,z)\right}\right}
