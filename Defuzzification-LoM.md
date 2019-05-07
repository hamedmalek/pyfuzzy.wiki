This function computes defuzzification on a fuzzy set using Last of Maxima(LoM) Method. 

# Syntax
y = defuzz_lom(mf1)

# Description
y = defuzz_lom(mf1) returns the largest value of the domain with maximum membership value.

The type of input fuzzy set mf1 is defined as dictionary. 

# Example
   If mf1 is a fuzzy set defined       as below:

   mf1 = {1: 0.5, 2: 0.3, 3: 0.85, 4: 0.35}

   y = defuzz_lom(mf1)





