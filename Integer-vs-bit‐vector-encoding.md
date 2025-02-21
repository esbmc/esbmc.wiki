Consider the following C program that resembles the Pythagorean theorem in mathematics:

````C
#include <assert.h>

int main() {
  _BitInt(100000) a = nondet_int();
  _BitInt(100000) b = nondet_int();
  _BitInt(100000) c = nondet_int();

  __ESBMC_assume(a > 0 && b > 0 && c > 0);

  assert((a * a) + (b * b) == (c * c));
}
````

This program verifies whether the values of a, b, and c satisfy the equation: a^2 + b^2 = c^2.

### SMT Solver Behavior

If we use bit-vector encoding, most state-of-the-art SMT solvers struggle to find a counterexample that refutes this assertion due to the large integers. However, if we use integer encoding, the solver can efficiently find a counterexample, as shown below:

````
[Counterexample]

State 1 file example1.c line 4 column 3 function main thread 0
----------------------------------------------------
  a = 1

State 2 file example1.c line 5 column 3 function main thread 0
----------------------------------------------------
  b = 1

State 3 file example1.c line 6 column 3 function main thread 0
----------------------------------------------------
  c = 2

State 4 file example1.c line 10 column 3 function main thread 0
----------------------------------------------------
Violated property:
  file example1.c line 10 column 3 function main
  assertion (a * a) + (b * b) == (c * c)
  a * a + b * b == c * c


VERIFICATION FAILED
````


* Bit-vector encoding makes it harder for SMT solvers to find counterexamples due to the complexity of bit-precise arithmetic at large bit-widths.
* Integer encoding allows solvers to quickly refute the assertion by finding a simple counterexample (e.g., a = 1, b = 1, c = 2).
* This demonstrates the impact of encoding choices on the efficiency of SMT-based verification tools.








