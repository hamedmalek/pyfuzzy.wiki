
# defuzz_centroid

Defuzzification Centroid is one of the defuzzification functions.

# Syntax
y=defuzz_centroid(mf1)

# Description

Centroid defuzzification returns the center of area under the curve. If you think of the area as a plate of equal density, the centroid is the point along the x axis about which this shape would balance.The type of input fuzzy set mf1 is defined as dictionary and a fuzzy set is considered discrete.we use this relationship to find center of gravity of a fuzzy set :

![f1]
# Example
mf1 = {1:0.5, 2:0.3, 3:0.85, 4: 0.35} :

y = defuzz_centroid(mf1)


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=z^{*}=\frac{\int\mu_{\mathrm{B}}(z).z\\mathrm{d}z}{\int\mu_{\mathrm{B}}(z)\mathrm{d}z}

