# 3.8 — Higher-Order Derivatives

## Definition

Since the derivative f'(x) is itself a function, we can differentiate it again to get the **second derivative**, differentiate that to get the **third derivative**, and so on.

| Order | Notation | Read as |
|-------|---------|---------|
| First | f'(x), dy/dx, y' | "f prime" |
| Second | f''(x), d²y/dx², y'' | "f double prime" |
| Third | f'''(x), d³y/dx³, y''' | "f triple prime" |
| nth | f^(n)(x), d^n y/dx^n | "f to the n" |

> Note: d²y/dx² is Leibniz notation — it does **not** mean (dy/dx)². The 2s indicate second-order differentiation.

---

## Computing Higher-Order Derivatives

**Example 1.** Find all derivatives of f(x) = x^4 - 3x^3 + 2x.

```
f'(x)   = 4x^3 - 9x^2 + 2
f''(x)  = 12x^2 - 18x
f'''(x) = 24x - 18
f^(4)(x) = 24
f^(n)(x) = 0   for n ≥ 5
```

**Pattern:** Every time we differentiate a polynomial, the degree drops by 1. After enough differentiations, it becomes zero.

---

**Example 2.** Find the nth derivative of f(x) = e^(2x).

```
f'(x)    = 2e^(2x)
f''(x)   = 4e^(2x) = 2²e^(2x)
f'''(x)  = 8e^(2x) = 2³e^(2x)
f^(n)(x) = 2^n e^(2x)
```

---

**Example 3.** Find the nth derivative of f(x) = sin x.

```
f'(x)    = cos x
f''(x)   = -sin x
f'''(x)  = -cos x
f^(4)(x) = sin x  ← cycle repeats every 4 steps
```

The derivatives cycle through: sin x → cos x → -sin x → -cos x → sin x → …

General formula:
```
f^(n)(x) = sin(x + nπ/2)
```

---

## Physical Interpretation

In kinematics, if s(t) is the position of an object at time t:

| Derivative | Meaning |
|-----------|---------|
| s'(t) = v(t) | velocity |
| s''(t) = a(t) | acceleration |
| s'''(t) | jerk (rate of change of acceleration) |

**Example 4.** A particle has position s(t) = t^4 - 4t^3 + 6t. Find when its acceleration is zero.

```
v(t) = s'(t) = 4t^3 - 12t^2 + 6
a(t) = s''(t) = 12t^2 - 24t = 12t(t - 2)
```

Acceleration is zero when t = 0 or t = 2.

---

## Geometric Interpretation: Concavity

The second derivative describes the **concavity** of a curve:

- **f''(x) > 0** on an interval → f is **concave up** (curves like a bowl ∪)
- **f''(x) < 0** on an interval → f is **concave down** (curves like a cap ∩)

An **inflection point** is where the concavity changes sign.

**Example 5.** Analyse the concavity of f(x) = x^4 - 2x².

```
f'(x) = 4x^3 - 4x
f''(x) = 12x^2 - 4
```

Set f''(x) = 0: 12x^2 = 4 → x = ±1/√3

| Interval | f''(x) | Concavity |
|---------|--------|-----------|
| x < -1/√3 | + | Concave up |
| -1/√3 < x < 1/√3 | - | Concave down |
| x > 1/√3 | + | Concave up |

Inflection points at x = ±1/√3.

---

## Higher-Order Implicit Differentiation

**Example 6.** Find y'' for x² + y² = 1.

From Section 3.7: y' = -x/y

Differentiate y' = -x/y again using the quotient rule (and remembering y is a function of x):

```
y'' = d/dx[-x/y] = [(-1)y - (-x)y'] / y²
    = (-y + x y') / y²
```

Substitute y' = -x/y:

```
y'' = (-y + x(-x/y)) / y²
    = (-y² - x²) / y^3
    = -(x² + y²) / y^3
    = -1/y^3    [since x² + y² = 1]
```

---

## The nth Derivative of Common Functions

| f(x) | f^(n)(x) |
|------|---------|
| x^m | m!/(m-n)! · x^(m-n)   (0 if n > m) |
| e^x | e^x |
| e^(ax) | a^n e^(ax) |
| sin x | sin(x + nπ/2) |
| cos x | cos(x + nπ/2) |
| ln x | (-1)^(n-1) (n-1)! / x^n   (n ≥ 1) |
| 1/x | (-1)^n n! / x^(n+1) |

These formulas are important in **Taylor series** (Chapter 8), where f(x) is expressed as an infinite sum involving all orders of derivatives.

---

## Connection to Taylor Series (Preview)

The Taylor series centred at a is:

```
f(x) = f(a) + f'(a)(x-a) + f''(a)/2! (x-a)² + f'''(a)/3! (x-a)³ + ...
```

Every term in this expansion requires computing a higher-order derivative — which is why we spend so much effort mastering differentiation now.

---

## Exercises

**Exercise 1.** Find f''(x) for:
- (a) f(x) = x^5 - 2x^3 + x
- (b) f(x) = xe^x
- (c) f(x) = ln x

**Exercise 2.** A particle has position s(t) = 2t^3 - 9t^2 + 12t - 4 (metres, t in seconds).
- (a) Find when the particle is at rest.
- (b) Find when its acceleration is zero.
- (c) Find when the particle is speeding up (velocity and acceleration have the same sign).

**Exercise 3.** Find d²y/dx² for the ellipse 4x² + 9y² = 36.

**Exercise 4.** Compute f^(50)(x) for f(x) = cos x.

<details>
<summary>Solutions</summary>

**1(a):** f'(x) = 5x^4 - 6x^2 + 1; f''(x) = 20x^3 - 12x

**1(b):** f'(x) = e^x + xe^x = e^x(1+x); f''(x) = e^x(1+x) + e^x = e^x(2+x)

**1(c):** f'(x) = 1/x; f''(x) = -1/x^2

**2(a):** v(t) = 6t^2 - 18t + 12 = 6(t-1)(t-2) = 0 at t = 1 and t = 2 s.

**2(b):** a(t) = 12t - 18 = 0 at t = 3/2 s.

**2(c):** v > 0 on (0,1) and (2,∞); a > 0 on (3/2, ∞); a < 0 on (0, 3/2).
         Same sign: t ∈ (0, 1) [both negative... check: v(0.5) = 6(0.25)-9+12 = 4.5 > 0, a(0.5) = 6-18 < 0. So (0,1) no.]
         t ∈ (2, ∞): v > 0 and a > 0. Speeding up for t > 2.
         t ∈ (1, 3/2): v < 0 and a < 0. Speeding up on (1, 3/2).

**3.** Differentiate 8x + 18y y' = 0 → y' = -4x/(9y).
     y'' = [-4(9y) - (-4x)·9y'] / (9y)^2 = [-36y + 36xy'] / 81y^2
     = [-36y + 36x(-4x/9y)] / 81y^2 = [-36y^2 - 16x^2] / (81y^3)
     = -4(9y^2 + 4x^2) / (81y^3) = -4·36/(81y^3) = -16/(9y^3).

**4.** The derivatives of cos cycle with period 4. 50 = 4·12 + 2, so f^(50)(x) = f''(x) = -cos x.

</details>

---
[← Previous: Implicit Differentiation](07-implicit-differentiation.md) | [Back to chapter index](README.md)

---
*End of Chapter 3 — Derivatives*

**Next chapter:** [Chapter 4 — Applications of Derivatives](../04-applications-of-derivatives/README.md)
