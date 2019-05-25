This function computes the composition of fuzzy relation.

# Syntax
`RoS= Compos_MaxProduct(R,S) `

# Description
Let `R ` be a relation that relates elements from universe `X `to universe `Y `, and let `S ` be a relation that relates elements from universe `Y ` to universe `Z `. relation between `X ` and `Z ` can be calculated as follows:

![f1]

The type of input fuzzy sets and the output is defined as dictionary. 

To obtain fuzzy relation `T ` as a composition between ralations `R ` and `S `, assume that we have a 2*2 matrix as `R ` and a 2*3 matrix as `S `, so we have a 2*3 matrix  `T ` as the composition between `R ` and `S `. For example Let `R ` and `S ` be as below:

R =\begin{bmatrix}
0.6 & 0.3 \\ 
 0.2& 0.9
\end{bmatrix} \; \; \; \,\; S=\begin{bmatrix}
1 & 0.5 & 0.3\\ 
0.8 & 4 & 0.7
\end{bmatrix}

For example to compute the (1,1) element of `T `, we should maximum the {((1,1)element of `R ` . (1,1)element of `S `) and ((1,2)element of `R ` . (2,1)element of `S `)}.
So `T ` as the output of composition would be :

T = \begin{bmatrix}
0.6 & 0.3 & 0.21\\ 
0.72 & 0.36 & 0.63
\end{bmatrix}

# Another Example

If `R` and `S` are fuzzy relation :

`R={(1,1):0.2, (1,2):0.1, (2,1):0.6, (2,2):0.8} `

`S={(1,1):0.5, (1,2):0.7, (1,3):0.6, (2,1):0.4, (2,2):0.8, (2,3):0.3} `

Regarding these inputs, `RoS ` as the output of our function would be:

`RoS={(1,1):0.1, (1,2):0.14, (1,3):0.12, (2,1):0.32, (2,2):0.64, (2,3):0.36} `


[f1]:http://chart.apis.google.com/chart?cht=tx&chl=\tilde{B}%20=max_{y\in{Y}}\left%20\{%20\mu_{\tilde{R}}(x,y).\mu_{\tilde{S}}(y,z)\%20\right%20\}
