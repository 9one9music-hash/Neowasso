# 142857 ∞ — The Geometry of Reptend Complementarity

Creator: Sydardta. Educational companion to NEOWASSO.

## Proven number theory
The first twenty base-10 full-reptend primes are 7, 17, 19, 23, 29, 47, 59, 61, 97, 109, 113, 131, 149, 167, 179, 181, 193, 223, 229, 233.
For each such prime p, the multiplicative order of 10 modulo p is p−1. Let k=(p−1)/2. Then 10^k ≡ −1 (mod p), because its square is 1 and its order is 2. In long division, r_i=10^i mod p, so r_(i+k)=p−r_i. With d_i=floor(10r_i/p), it follows that d_(i+k)=9−d_i. The two equal-length decimal halves therefore sum to k nines (Midy's theorem). After 2k steps the original remainder and digit recur.

Examples: 1/7 = 0.142857…; 142+857=999. 1/17 = 0.0588235294117647…; 05882352+94117647=99999999. Preserve leading zeros.

## Geometric models
Represent the period by a circle, placing complementary digits at antipodal points. A Möbius ribbon can encode a two-state orientation reversal: one traversal corresponds to k steps and two to 2k steps. A torus S¹×S¹ can represent two independent cyclic coordinates, such as the phases of two reptend sequences. These are constructed visual models, not claims that the Möbius strip and torus are topologically identical. A torus is orientable; a Möbius strip is not. Physical toroidal fields require independent governing equations and empirical validation.

## Oracle and game design
Two D20 dice select the twenty primes independently, yielding 400 ordered pairs. Each roll reveals two corresponding cards and reflective koans. The virtues are creative associations, not mathematical consequences. The first seven are Empathy, Equality, Compassion, Gratitude, Wu Wei, Satori and Love.

## Reproduce the arithmetic
```python
primes = [7,17,19,23,29,47,59,61,97,109,113,131,149,167,179,181,193,223,229,233]
for p in primes:
    r=1; digits=[]; seen=set()
    while r not in seen:
        seen.add(r)
        d,r=divmod(10*r,p)
        digits.append(d)
    k=(p-1)//2
    assert r==1 and len(digits)==p-1
    assert all(digits[i]+digits[i+k]==9 for i in range(k))
    print(p, ''.join(map(str,digits)))
```

This document is offered under the MIT License (see accompanying REPTEND-LICENSE.txt).
