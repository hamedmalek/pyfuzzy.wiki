![f11]

In fuzzy logic, linguistic hedges such as very, more, much, slightly, etc. can be viewed as an operator which acts on the fuzzy set to represent the meaning of its operand. This function approximates "slightly" as a linguistic hedge on the target set using the square root operand on each item's membership value. 

# Syntax
A'= slightly(A)

# Description
The input is a dictionary `A` as a fuzzy set and as output it returns another dictionary `A'` which is the square root of each items' membership in `A` :

![f2]

# Example

The fuzzy set `A` represents the cold weather in the following way:

`A = {1: 1, 2: 0.64, 3: 0.25, 4: 0.04}`

where `1` is the highest temperature and `4` is the lowest one.

`A'` as slightly cold weather shows how this function has modified the memberships to increase the contribution of mild temperatures (3 & 4) in the new fuzzy set: 

`A' = {1: 1, 2: 0.8, 3: 0.5, 4: 0.2}`

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=A

[f1]: https://chart.apis.google.com/chart?cht=tx&chl=A


[f11]: http://chart.apis.google.com/chart?cht=tx&chl=\mu_A%27\(x\)={\mu_A\(x\)}^{\frac{1}{2}}