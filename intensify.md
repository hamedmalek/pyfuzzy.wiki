This function compute intensify of a fuzzy set as a kind of linguistic hedges


# Syntax
intensify (A)

# Description
The result is a dictionary as a fuzzy set shows the intensify of the set, where:

![f1]

Also the input should be a dictionary that define a fuzzy set.

# Example
If A is a fuzzy set as input like:

A = {1: 0.8, 2: 0.5, 3: 1.0, 4: 0.3}

Calling function:

Result = intensify (A)

The result is:

Result = {1: 0.92, 2: 0.5, 3: 1.0, 4: 0.18}


[f1]:http://chart.apis.google.com/chart?cht=tx&chl=a=\left{\2\mu_a^2\(y\),\hspace[]{110}0\le\mu_a\(y\)\le\0.5\vspace[]{15}\\\\%20\1-2[1-\mu_a\(y\)]^2,\hspace[]{40}0.5<\mu_a\(y\)\le\1\right

