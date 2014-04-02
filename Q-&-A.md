##### Glue Grammars (Jonny)
two glue grammars are created for each non-terminal S --> (X, X) and S --> (S X, S X)

##### Grammar Extraction Orders (Jonny)
In the order that is according to left hand of the rules:
1. constituent, e.g. NN, JJ


i. constituent, e.g. NN, JJ
2. ii. concat, e.g. A + B  (double concat A+B+C is too high-cost in decoding)
3. iii. CCG, e.g. A/B or A\B
4. iiii. X  (given different circumstances, see Jonny's github check-in notes, reverse engineered from SAMT)

In the decoding process, these grammars are treated equally and only differ by the features, e.g. ContainX= 0 or 1. And once X is involved, all its parent nodes will only possibly be X.

##### MERT vs. PRO
MERT is good for < 15 features; PRO is faster for a lot of features.

More about PRO, refer to the paper "Tuning as Ranking" written by Mark Hopkins and Jonathan May

##### decoding space N?-best
1)  default 300 is generally large enough to have some reasonable outputs

2)  have to provide tuning data in order to make a reasonable model



