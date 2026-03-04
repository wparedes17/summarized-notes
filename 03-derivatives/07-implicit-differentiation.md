# 3.7 — Implicit Differentiation

## Explicit vs Implicit Functions

So far, functions have been given **explicitly**: y = f(x), where y is isolated on one side.

Sometimes a curve is defined **implicitly** by an equation F(x, y) = 0 that cannot (or is inconvenient to) be solved for y.

**Examples of implicit curves:**

| Equation | Curve |
|----------|-------|
| x² + y² = 25 | Circle of radius 5 |
| x³ + y³ = 3xy | Folium of Descartes |
| x² + xy + y² = 1 | Ellipse |
| sin(xy) = y | Cannot be solved for y |

---

## The Technique

**Key idea:** Treat y as a function of x (even if we cannot write it explicitly), and apply the chain rule whenever we differentiate a term containing y.

Concretely: d/dx[y^n] = n y^(n-1) · dy/dx

Then solve the resulting equation for dy/dx.

---

## Step-by-Step Procedure

1. Differentiate both sides of the equation with respect to x.
2. Every term containing y gets an extra factor of dy/dx (chain rule).
3. Collect all terms with dy/dx on one side.
4. Factor out dy/dx and solve.

---

## Worked Examples

**Example 1.** Find dy/dx for x² + y² = 25.

```
d/dx[x²] + d/dx[y²] = d/dx[25]
2x + 2y dy/dx = 0
dy/dx = -x/y
```

**Geometric check:** At the point (3, 4) on this circle, dy/dx = -3/4. The radius at (3,4) has slope 4/3, and indeed -3/4 is the negative reciprocal — the tangent is perpendicular to the radius. ✓

---

**Example 2.** Find dy/dx for x³ + y³ = 6xy.

Differentiate both sides:

```
3x² + 3y² dy/dx = 6y + 6x dy/dx

Collect dy/dx terms:
3y² dy/dx - 6x dy/dx = 6y - 3x²
dy/dx (3y² - 6x) = 6y - 3x²
dy/dx = (6y - 3x²) / (3y² - 6x) = (2y - x²) / (y² - 2x)
```

---

**Example 3.** Find dy/dx for sin(x + y) = y cos x.

Differentiate (product rule on the right, chain rule on the left):

```
cos(x + y) · (1 + dy/dx) = (dy/dx) cos x - y sin x

cos(x+y) + cos(x+y) dy/dx = cos x dy/dx - y sin x

Solve:
cos(x+y) + y sin x = cos x dy/dx - cos(x+y) dy/dx
cos(x+y) + y sin x = dy/dx [cos x - cos(x+y)]

dy/dx = [cos(x+y) + y sin x] / [cos x - cos(x+y)]
```

---

**Example 4.** Find the equation of the tangent line to x² + xy + y² = 7 at the point (1, 2).

First, verify the point is on the curve: 1 + 2 + 4 = 7 ✓

Differentiate implicitly:

```
2x + y + x dy/dx + 2y dy/dx = 0
dy/dx (x + 2y) = -2x - y
dy/dx = -(2x + y) / (x + 2y)
```

At (1, 2):

```
dy/dx = -(2 + 2) / (1 + 4) = -4/5
```

Tangent line:

```
y - 2 = -4/5 (x - 1)
y = -4x/5 + 4/5 + 2 = -4x/5 + 14/5
```

---

## Derivatives of Inverse Trig Functions

Implicit differentiation is the standard way to derive formulas for inverse trig derivatives.

**Derivation of d/dx [arcsin x]:**

Let y = arcsin x, so sin y = x (with -π/2 ≤ y ≤ π/2).

Differentiate implicitly:

```
cos y · dy/dx = 1
dy/dx = 1/cos y
```

Since sin y = x and cos y ≥ 0 on [-π/2, π/2]: cos y = √(1 - sin²y) = √(1 - x²)

```
d/dx [arcsin x] = 1 / √(1 - x²)
```

### All Inverse Trig Derivatives

| Function | Derivative | Domain |
|----------|-----------|--------|
| arcsin x | 1 / √(1-x²) | \|x\| < 1 |
| arccos x | -1 / √(1-x²) | \|x\| < 1 |
| arctan x | 1 / (1+x²) | all x |
| arcsec x | 1 / (\|x\|√(x²-1)) | \|x\| > 1 |
| arccsc x | -1 / (\|x\|√(x²-1)) | \|x\| > 1 |
| arccot x | -1 / (1+x²) | all x |

> **Note:** arccos and arcsin differ only by a minus sign. This is consistent with arcsin x + arccos x = π/2 for all x ∈ [-1,1].

---

**Example 5.** Differentiate f(x) = arctan(x²).

Chain rule with outer = arctan, inner = x²:

```
f'(x) = 1/(1+(x²)²) · 2x = 2x / (1 + x^4)
```

**Example 6.** Differentiate g(x) = arcsin(e^x).

```
g'(x) = 1/√(1 - e^(2x)) · e^x = e^x / √(1 - e^(2x))
```

---

## Exercises

**Exercise 1.** Find dy/dx by implicit differentiation:
- (a) x² + y² = 4x
- (b) y^4 + xy = x³
- (c) e^y = x + y

**Exercise 2.** Find the tangent line to y² - xy = 6 at (1, 3).

**Exercise 3.** Find d²y/dx² for x² + y² = 1. *(Differentiate dy/dx implicitly again.)*

**Exercise 4.** Differentiate:
- (a) f(x) = arctan(ln x)
- (b) g(x) = arcsin(x) · arccos(x)

<details>
<summary>Solutions</summary>

**1(a):** 2x + 2y y' = 4; y' = (4-2x)/(2y) = (2-x)/y

**1(b):** 4y³ y' + y + x y' = 3x²; y'(4y³+x) = 3x² - y; y' = (3x²-y)/(4y³+x)

**1(c):** e^y y' = 1 + y'; y'(e^y - 1) = 1; y' = 1/(e^y - 1)

**2.** Differentiate: 2y y' - y - x y' = 0; y'(2y-x) = y; y' = y/(2y-x).
     At (1,3): y' = 3/(6-1) = 3/5. Tangent: y - 3 = (3/5)(x-1) → y = (3/5)x + 12/5.

**3.** From x² + y² = 1: dy/dx = -x/y.
     Differentiate again: d²y/dx² = [(-1)y - (-x)y'] / y² = (-y + x · (-x/y)) / y²
     = (-y² - x²) / y^3 = -1/y^3.

**4(a):** f'(x) = 1/(1+(ln x)²) · 1/x = 1/[x(1+(ln x)²)]

**4(b):** g'(x) = 1/√(1-x²) · arccos x + arcsin x · (-1/√(1-x²))
         = [arccos x - arcsin x] / √(1-x²)

</details>

---
[← Previous: Derivatives of Exp and Log](06-derivatives-of-exp-and-log.md) | [Back to chapter index](README.md) | [Next: Higher-Order Derivatives →](08-higher-order-derivatives.md)
