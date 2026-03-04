# 3.2 — Basic Differentiation Rules

Computing derivatives from the limit definition every time would be tedious. The following rules let us differentiate algebraic functions quickly and systematically.

---

## The Constant Rule

**Theorem:** If f(x) = c (a constant), then f'(x) = 0.

**Proof:**
```
f'(x) = lim_{h→0} [c - c] / h = lim_{h→0} 0 = 0
```

**Intuition:** A constant function has no slope — it is perfectly flat.

---

## The Power Rule

**Theorem:** If f(x) = x^n where n is any real number, then

```
f'(x) = n x^(n-1)
```

**Examples:**

| f(x) | f'(x) |
|------|-------|
| x^5 | 5x^4 |
| x^(-2) | -2x^(-3) |
| x^(1/2) = √x | (1/2)x^(-1/2) |
| x^(2/3) | (2/3)x^(-1/3) |
| x | 1 |

> **Tip:** Always rewrite roots and reciprocals as powers before differentiating.
>
> √x = x^(1/2), 1/x³ = x^(-3), ∛(x²) = x^(2/3)

---

## The Constant Multiple Rule

**Theorem:** If c is a constant and f is differentiable, then

```
d/dx [c f(x)] = c f'(x)
```

**Example:** d/dx [7x^4] = 7 · 4x^3 = 28x^3

---

## The Sum and Difference Rules

**Theorem:** If f and g are differentiable, then

```
d/dx [f(x) + g(x)] = f'(x) + g'(x)
d/dx [f(x) - g(x)] = f'(x) - g'(x)
```

Derivatives distribute over addition and subtraction.

---

## Differentiating Polynomials

Combining the rules above lets us differentiate any polynomial term by term.

**Example 1.** Differentiate f(x) = 4x^5 - 3x^3 + 7x - 2.

```
f'(x) = 4·5x^4 - 3·3x^2 + 7·1 - 0
      = 20x^4 - 9x^2 + 7
```

**Example 2.** Differentiate g(x) = x^3 / 4 - 5/x² + √x.

First, rewrite using exponents:

```
g(x) = (1/4)x^3 - 5x^(-2) + x^(1/2)
```

Then differentiate:

```
g'(x) = (1/4)·3x^2 - 5·(-2)x^(-3) + (1/2)x^(-1/2)
       = (3/4)x^2 + 10x^(-3) + 1/(2√x)
       = (3/4)x^2 + 10/x^3 + 1/(2√x)
```

---

## Tangent Lines and Instantaneous Rate of Change

**Example 3.** Find the tangent line to f(x) = 2x^3 - 5x + 1 at x = -1.

```
f'(x) = 6x^2 - 5
f'(-1) = 6(1) - 5 = 1       ← slope
f(-1) = 2(-1) - 5(-1) + 1 = -2 + 5 + 1 = 4   ← y-value
```

Tangent line: y - 4 = 1(x + 1)  →  **y = x + 5**

---

## Normal Lines

The **normal line** at a point is perpendicular to the tangent line. Its slope is the negative reciprocal of the tangent slope.

```
slope of normal = -1 / f'(a)     (when f'(a) ≠ 0)
```

**Example 4.** From Example 3, the tangent slope at x = -1 is 1, so the normal slope is -1, and the normal line is:

```
y - 4 = -1(x + 1)   →   y = -x + 3
```

---

## Higher Powers and Fractional Exponents — Practice

**Example 5.** Differentiate h(x) = 3x^(4/3) - 2x^(-1/2).

```
h'(x) = 3 · (4/3) x^(1/3) - 2 · (-1/2) x^(-3/2)
       = 4x^(1/3) + x^(-3/2)
       = 4∛x + 1/x^(3/2)
```

---

## Summary of Rules So Far

```
d/dx [c]       = 0
d/dx [x^n]     = n x^(n-1)
d/dx [c f]     = c f'
d/dx [f ± g]   = f' ± g'
```

---

## Exercises

**Exercise 1.** Differentiate each function:
- (a) f(x) = 6x^4 - 2x^2 + x - 9
- (b) g(x) = 5/x^4 - 3√x + 7
- (c) h(x) = (x^3 + 2x) / x  *(simplify first)*

**Exercise 2.** Find all points on y = x^3 - 3x where the tangent is horizontal.

**Exercise 3.** The position of a particle is s(t) = t^4 - 8t^2 + 3 (metres, t in seconds). Find its velocity and acceleration at t = 2.

<details>
<summary>Solutions</summary>

**1(a):** f'(x) = 24x^3 - 4x + 1

**1(b):** g(x) = 5x^(-4) - 3x^(1/2) + 7, so g'(x) = -20x^(-5) - (3/2)x^(-1/2) = -20/x^5 - 3/(2√x)

**1(c):** Simplify: h(x) = x^2 + 2 (for x ≠ 0), so h'(x) = 2x.

**2.** Horizontal tangent when y' = 0: y' = 3x^2 - 3 = 0 → x = ±1. Points: (1, -2) and (-1, 2).

**3.** v(t) = s'(t) = 4t^3 - 16t; v(2) = 32 - 32 = **0 m/s**.
     a(t) = v'(t) = 12t^2 - 16; a(2) = 48 - 16 = **32 m/s²**.

</details>

---
[← Previous: Introduction](01-introduction-to-derivatives.md) | [Back to chapter index](README.md) | [Next: Product and Quotient Rules →](03-product-and-quotient-rules.md)
