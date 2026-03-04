# 3.5 — Derivatives of Trigonometric Functions

## The Six Basic Trig Derivatives

| Function | Derivative | Memory note |
|----------|-----------|-------------|
| sin x | cos x | |
| cos x | -sin x | note the **minus sign** |
| tan x | sec² x | derived from sin/cos |
| csc x | -csc x cot x | |
| sec x | sec x tan x | |
| cot x | -csc² x | |

> **Tip:** The three "co-" functions (cos, csc, cot) all have a minus sign in their derivative. The three non-co functions do not.

---

## Derivation of d/dx [sin x] = cos x

Using the limit definition and two standard limits:

```
lim_{θ→0} sin θ / θ = 1     and     lim_{θ→0} (cos θ - 1) / θ = 0
```

**Proof:**

```
d/dx [sin x] = lim_{h→0} [sin(x+h) - sin x] / h

Use sin(x+h) = sin x cos h + cos x sin h:

= lim_{h→0} [sin x cos h + cos x sin h - sin x] / h
= lim_{h→0} [sin x (cos h - 1)/h + cos x (sin h/h)]
= sin x · 0 + cos x · 1
= cos x
```

---

## Derivation of d/dx [cos x] = -sin x

Similar proof using cos(x+h) = cos x cos h - sin x sin h:

```
d/dx [cos x] = lim_{h→0} [cos x cos h - sin x sin h - cos x] / h
             = cos x · 0 - sin x · 1
             = -sin x
```

---

## Derivation of d/dx [tan x] = sec² x

Already shown in the Quotient Rule notes (Section 3.3):

```
d/dx [sin x / cos x] = (cos²x + sin²x) / cos²x = 1/cos²x = sec²x
```

---

## Derivatives of csc, sec, cot

**d/dx [sec x]:** Write sec x = (cos x)^(-1) and use the chain rule:

```
d/dx [(cos x)^(-1)] = -(cos x)^(-2) · (-sin x) = sin x / cos²x = sec x tan x
```

**d/dx [csc x]:** Write csc x = (sin x)^(-1):

```
d/dx [(sin x)^(-1)] = -(sin x)^(-2) · cos x = -cos x / sin²x = -csc x cot x
```

**d/dx [cot x]:** Quotient rule on cos x / sin x:

```
d/dx [cot x] = (-sin²x - cos²x) / sin²x = -1/sin²x = -csc²x
```

---

## Worked Examples

**Example 1.** Differentiate f(x) = x² sin x.

Product rule:
```
f'(x) = 2x sin x + x² cos x
```

**Example 2.** Differentiate g(x) = sin(3x² + 1).

Chain rule:
```
g'(x) = cos(3x² + 1) · 6x = 6x cos(3x² + 1)
```

**Example 3.** Differentiate h(x) = tan²x.

Chain rule (outer: u², inner: tan x):
```
h'(x) = 2 tan x · sec²x
```

**Example 4.** Differentiate k(x) = sec x / (1 + tan x).

Quotient rule:
```
k'(x) = [sec x tan x (1 + tan x) - sec x · sec²x] / (1 + tan x)²
       = sec x [tan x + tan²x - sec²x] / (1 + tan x)²
```

Using sec²x = 1 + tan²x → tan²x - sec²x = -1:

```
       = sec x [tan x - 1] / (1 + tan x)²
```

**Example 5.** Differentiate y = cos(e^x).

Chain rule:
```
dy/dx = -sin(e^x) · e^x = -e^x sin(e^x)
```

---

## Useful Trig Identities for Simplification

When simplifying derivatives of trig functions, these identities are frequently helpful:

```
sin²x + cos²x = 1
1 + tan²x = sec²x
1 + cot²x = csc²x

sin 2x = 2 sin x cos x
cos 2x = cos²x - sin²x = 1 - 2sin²x = 2cos²x - 1
```

---

## Second Derivatives of Trig Functions

```
d²/dx² [sin x] = d/dx [cos x] = -sin x
d²/dx² [cos x] = d/dx [-sin x] = -cos x
```

This means sin x and cos x are solutions to the **differential equation** y'' = -y — a fact central to modelling oscillation in physics and engineering.

---

## Exercises

**Exercise 1.** Differentiate:
- (a) f(x) = 3 sin x - 4 cos x
- (b) g(x) = x tan x
- (c) h(x) = sin x / x²
- (d) k(x) = sec(x³)

**Exercise 2.** Find all x ∈ [0, 2π] where the tangent to y = sin x + cos x is horizontal.

**Exercise 3.** Verify that y = A sin x + B cos x satisfies y'' + y = 0 for any constants A, B.

**Exercise 4.** Differentiate f(x) = cos²x using two methods:
- (a) Chain rule on (cos x)²
- (b) Identity: cos²x = (1 + cos 2x)/2

<details>
<summary>Solutions</summary>

**1(a):** f'(x) = 3 cos x + 4 sin x

**1(b):** g'(x) = tan x + x sec²x

**1(c):** h'(x) = (x² cos x - 2x sin x) / x^4 = (x cos x - 2 sin x) / x^3

**1(d):** k'(x) = sec(x³) tan(x³) · 3x² = 3x² sec(x³) tan(x³)

**2.** y' = cos x - sin x = 0 → tan x = 1 → x = π/4 and x = 5π/4

**3.** y' = A cos x - B sin x; y'' = -A sin x - B cos x = -(A sin x + B cos x) = -y.
     So y'' + y = 0. ✓

**4(a):** f'(x) = 2 cos x · (-sin x) = -2 sin x cos x = -sin 2x

**4(b):** f(x) = 1/2 + (1/2)cos 2x → f'(x) = -(1/2) · 2 sin 2x = -sin 2x ✓

</details>

---
[← Previous: Chain Rule](04-chain-rule.md) | [Back to chapter index](README.md) | [Next: Derivatives of Exponentials and Logarithms →](06-derivatives-of-exp-and-log.md)
