# 3.4 — The Chain Rule

## Composite Functions

A **composite function** is formed by applying one function inside another:

```
(f ∘ g)(x) = f(g(x))
```

**Example:** h(x) = sin(x²) is the composition of f(u) = sin u with g(x) = x².

The Chain Rule tells us how to differentiate composites.

---

## The Chain Rule

**Theorem:** If g is differentiable at x and f is differentiable at g(x), then the composite h(x) = f(g(x)) is differentiable at x, and:

```
h'(x) = f'(g(x)) · g'(x)
```

**In Leibniz notation:** If y = f(u) and u = g(x), then

```
dy/dx = (dy/du) · (du/dx)
```

**Memory aid:** *"derivative of the outside (leaving the inside alone) times derivative of the inside"*

---

## Identifying the Composition

The key skill is recognising which function is "outside" and which is "inside."

| h(x) | Outside f | Inside g | h'(x) |
|------|-----------|----------|-------|
| (x² + 1)^5 | u^5 | x² + 1 | 5(x²+1)^4 · 2x |
| sin(3x) | sin u | 3x | cos(3x) · 3 |
| e^(x²) | e^u | x² | e^(x²) · 2x |
| √(x³ - x) | √u | x³ - x | 1/(2√(x³-x)) · (3x²-1) |
| ln(cos x) | ln u | cos x | 1/cos x · (-sin x) = -tan x |

---

## Worked Examples

**Example 1.** Differentiate h(x) = (3x² - 5)^7.

- Outside: u^7, derivative 7u^6
- Inside: 3x² - 5, derivative 6x

```
h'(x) = 7(3x² - 5)^6 · 6x = 42x(3x² - 5)^6
```

---

**Example 2.** Differentiate y = sin(x³ + 2x).

```
dy/dx = cos(x³ + 2x) · (3x² + 2)
```

---

**Example 3.** Differentiate f(x) = e^(tan x).

```
f'(x) = e^(tan x) · sec²x
```

---

**Example 4.** Differentiate g(x) = √(1 + x²).

Rewrite: g(x) = (1 + x²)^(1/2)

```
g'(x) = (1/2)(1 + x²)^(-1/2) · 2x
       = x / √(1 + x²)
```

---

## Chaining More Than Once

When functions are nested more than two levels deep, apply the Chain Rule repeatedly from the outside in.

**Example 5.** Differentiate h(x) = sin²(e^x).

Three layers: sin²(·) → sin(·) → e^x

```
h(x) = [sin(e^x)]²

Step 1 (outer power):  2 sin(e^x) · d/dx[sin(e^x)]
Step 2 (inner sin):    d/dx[sin(e^x)] = cos(e^x) · e^x

h'(x) = 2 sin(e^x) · cos(e^x) · e^x
       = e^x sin(2e^x)   [using 2 sin θ cos θ = sin 2θ]
```

---

## Combining Chain Rule with Product/Quotient Rules

**Example 6.** Differentiate f(x) = x² sin(x³).

Use the product rule; the second factor needs the chain rule:

```
f'(x) = 2x · sin(x³) + x² · cos(x³) · 3x²
       = 2x sin(x³) + 3x^4 cos(x³)
```

**Example 7.** Differentiate g(x) = e^(2x) / (x² + 1).

Use the quotient rule; the numerator needs the chain rule:

```
g'(x) = [2e^(2x)(x²+1) - e^(2x)(2x)] / (x²+1)²
       = 2e^(2x)[x²+1-x] / (x²+1)²
       = 2e^(2x)(x²-x+1) / (x²+1)²
```

---

## Leibniz Notation and the Chain Rule

The Leibniz form dy/dx = (dy/du)(du/dx) looks like fractions cancelling. While this is not literally fraction cancellation, the notation is designed to make the chain rule intuitive.

**Example 8.** Let y = u³ + 1 and u = sin x. Find dy/dx.

```
dy/du = 3u²        du/dx = cos x

dy/dx = 3u² · cos x = 3 sin²x · cos x
```

---

## Exercises

**Exercise 1.** Differentiate:
- (a) f(x) = (5x³ - 2)^4
- (b) g(x) = cos(x² + π)
- (c) h(x) = (ln x)^5
- (d) k(x) = e^(√x)

**Exercise 2.** Find the slope of the tangent to y = √(3x + 1) at x = 1.

**Exercise 3.** Differentiate f(x) = sin(cos(x²)).

**Exercise 4.** A particle moves with position s(t) = (t² + 1)^(3/2). Find its velocity.

<details>
<summary>Solutions</summary>

**1(a):** f'(x) = 4(5x³-2)^3 · 15x² = 60x²(5x³-2)^3

**1(b):** g'(x) = -sin(x²+π) · 2x

**1(c):** h'(x) = 5(ln x)^4 · (1/x)

**1(d):** k'(x) = e^(√x) · (1/(2√x))

**2.** y' = 3/(2√(3x+1)); at x=1: y' = 3/(2·2) = **3/4**

**3.** f'(x) = cos(cos(x²)) · (-sin(x²)) · 2x = -2x sin(x²) cos(cos(x²))

**4.** v(t) = s'(t) = (3/2)(t²+1)^(1/2) · 2t = 3t√(t²+1)

</details>

---
[← Previous: Product and Quotient Rules](03-product-and-quotient-rules.md) | [Back to chapter index](README.md) | [Next: Derivatives of Trig Functions →](05-derivatives-of-trig-functions.md)
