# Prime-power contribution to Chebyshev's psi function

## Scope

This note isolates the contribution of prime powers with exponent at least two in
Chebyshev's function. It proves an asymptotic statement about that contribution.
**It does not prove the Riemann Hypothesis (RH), nor does it claim a new proof of RH.**

## Definitions

Let
```
Lambda(n) = log(p), if n = p^k for a prime p and integer k >= 1,
             0, otherwise.

psi(x)   = sum_{n <= x} Lambda(n)
theta(x) = sum_{p <= x} log(p).
```

For real x >= 2, define the higher-prime-power contribution
```
E2(x) = psi(x) - theta(x)
      = sum_{k >= 2} theta(x^(1/k)),
```
where the sum ends at k = floor(log_2 x).

The identity follows by grouping the terms of psi(x) according to the exponent k. Each prime power p^k contributes log(p), not k log(p).

## Theorem

As x tends to infinity,
```
E2(x) ~ sqrt(x),
```
or equivalently,
```
E2(x) / sqrt(x) -> 1.
```

## Proof

Separate the square contribution:
```
E2(x) = theta(sqrt(x))
      + sum_{3 <= k <= floor(log_2 x)} theta(x^(1/k)).
```

The Prime Number Theorem in its Chebyshev-function form states
```
theta(y) ~ y.
```
Consequently,
```
theta(sqrt(x)) / sqrt(x) -> 1.
```

Also, the standard Chebyshev bound gives theta(y) = O(y). For every k >= 3,
x^(1/k) <= x^(1/3). There are at most O(log x) such exponents. Therefore
```
0 <= sum_{3 <= k <= floor(log_2 x)} theta(x^(1/k))
   = O(x^(1/3) log x).
```

After division by sqrt(x), this remainder is
```
O(log(x) / x^(1/6)) = o(1).
```

Combining the two parts gives
```
E2(x) / sqrt(x) = 1 + o(1),
```
which proves the theorem.

## Consequence for the error in psi(x)

Since
```
psi(x) - x = (theta(x) - x) + E2(x),
```
the theorem implies
```
(psi(x) - x) / sqrt(x)
  = (theta(x) - x) / sqrt(x) + 1 + o(1).
```

Thus the higher prime powers contribute an asymptotic term of size sqrt(x).
In particular, because E2(x) = O(sqrt(x)), the bounds
```
psi(x) - x = O(sqrt(x) log^2(x))
```
and
```
theta(x) - x = O(sqrt(x) log^2(x))
```
are equivalent. This equivalence does not establish either bound; proving the
corresponding global estimate remains the difficult part relevant to RH.

## Numerical observations

The following values were computed by summing log(p) once for each prime power
p^k <= x with k >= 2. They are finite numerical checks, not part of the proof.

| x | square terms / sqrt(x) | exponents k >= 3 / sqrt(x) | E2(x) / sqrt(x) |
|---:|---:|---:|---:|
| 100,000 | 0.930461799 | 0.227484455 | 1.157946254 |
| 300,000 | 0.935000166 | 0.184134095 | 1.119134260 |
| 1,000,000 | 0.956245265 | 0.146177205 | 1.102422470 |
| 10,000,000 | 0.967911398 | 0.094640930 | 1.062552328 |

Additional sampled values of E2(x)/sqrt(x) were:
- x = 175,620: 1.1370821064
- x = 200,000: 1.1358635296
- x = 302,830: 1.1215334608
- x = 500,000: 1.1245502206
- x = 5,000,000: 1.0733365227

These samples are consistent with the theorem but do not independently prove a limit.

## Reproducible Python check

```python
import math
from sympy import primerange

targets = [100_000, 300_000, 1_000_000, 10_000_000]
limit = max(targets)

for x in targets:
    e2 = 0.0
    square = 0.0
    higher = 0.0

    for p in primerange(2, math.isqrt(x) + 1):
        p = int(p)
        lp = math.log(p)
        power = p * p
        exponent = 2

        while power <= x:
            e2 += lp
            if exponent == 2:
                square += lp
            else:
                higher += lp
            power *= p
            exponent += 1

    root = math.sqrt(x)
    print(
        x,
        "squares/sqrt(x) =", square / root,
        "higher/sqrt(x) =", higher / root,
        "E2/sqrt(x) =", e2 / root,
    )
```

## References / mathematical inputs

- The Prime Number Theorem, in the equivalent form theta(x) ~ x.
- The classical Chebyshev estimate theta(x) = O(x).

The proof above is conditional only on these established theorems; it is not a
proof of RH and makes no claim about the location of nontrivial zeros of zeta.
