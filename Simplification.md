In calc, simplification is a recursive operation through the tree. Each [operator node](https://github.com/Avid29/Calc/wiki/Operator-nodes) does its best to simplify itself and then returns the result.

[Sample: 4\*5+2\*3](https://github.com/Avid29/Calc/wiki/Basic-simplification-walk-through)

This is incredibly simple when everything is numerical, but gets far more complicated once you add variables into the expression (pun intended). Calc solves this with additive terms and multiplicative terms.