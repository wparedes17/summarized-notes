# 3.3 — Product and Quotient Rules

## Why We Need New Rules

The derivative of a product is **not** the product of the derivatives:

```
d/dx [f(x) · g(x)]  ≠  f'(x) · g'(x)   ← WRONG
```

Verify with a simple example: let f(x) = x and g(x) = x.
- LHS: d/dx [x · x] = d/dx [x²] = 2x
- RHS: 1 · 1 = 1   ✗

We need the **Product Rule** and **Quotient Rule**.

---

## The Product Rule

**Theorem:** If f and g are differentiable, then

```
d/dx [f(x) · g(x)] = f'(x) g(x) + f(x) g'(x)
```

**Memory aid:** *"derivative of first times second, plus first times derivative of second"*

### Proof Sketch

```
lim_{h→0} [f(x+h)g(x+h) - f(x)g(x)] / h

Add and subtract f(x)g(x+h) in the numerator:

= lim_{h→0} {[f(x+h) - f(x)]g(x+h)/h + f(x)[g(x+h) - g(x)]/h}
= f'(x)·g(x) + f(x)·g'(x)
```

(Uses the fact that g is continuous, so g(x+h) → g(x) as h → 0.)

---

### Product Rule Examples

**Example 1.** Differentiate f(x) = x³ · sin x.

```
f'(x) = (3x²)(sin x) + (x³)(cos x)
      = 3x² sin x + x³ cos x
```

**Example 2.** Differentiate g(x) = (2x + 1)(x² - 3x + 5).

*Method 1 — Product Rule:*

```
g'(x) = (2)(x² - 3x + 5) + (2x + 1)(2x - 3)
      = 2x² - 6x + 10 + 4x² - 6x + 2x - 3
      = 6x² - 10x + 7
```

*Method 2 — Expand first:*

```
g(x) = 2x³ - 6x² + 10x + x² - 3x + 5 = 2x³ - 5x² + 7x + 5
g'(x) = 6x² - 10x + 7   ✓
```

**Example 3.** Differentiate h(x) = √x · e^x.

```
h'(x) = (1/(2√x)) · e^x + √x · e^x
      = e^x [1/(2√x) + √x]
      = e^x · (1 + 2x) / (2√x)
```

---

## The Quotient Rule

**Theorem:** If f and g are differentiable and g(x) ≠ 0, then

```
d/dx [f(x) / g(x)] = [f'(x) g(x) - f(x) g'(x)] / [g(x)]²
```

**Memory aid:** *"low d-high minus high d-low, over low squared"*
(where "high" = numerator, "low" = denominator)

---

### Quotient Rule Examples

**Example 4.** Differentiate f(x) = x² / (x + 1).

```
f'(x) = [(2x)(x+1) - (x²)(1)] / (x+1)²
      = [2x² + 2x - x²] / (x+1)²
      = (x² + 2x) / (x+1)²
      = x(x + 2) / (x+1)²
```

**Example 5.** Differentiate g(x) = (3x - 1) / (x² + 4).

```
g'(x) = [(3)(x² + 4) - (3x - 1)(2x)] / (x² + 4)²
      = [3x² + 12 - 6x² + 2x] / (x² + 4)²
      = (-3x² + 2x + 12) / (x² + 4)²
```

**Example 6.** Derive the derivative of tan x using the quotient rule.

```
tan x = sin x / cos x

d/dx [tan x] = [(cos x)(cos x) - (sin x)(-sin x)] / cos²x
             = [cos²x + sin²x] / cos²x
             = 1 / cos²x
             = sec²x
```

Therefore **d/dx [tan x] = sec² x**.

---

## When to Use Which Method

| Situation | Preferred approach |
|-----------|-------------------|
| Product with simple factors | Product rule |
| Product that can be expanded | Expand first (saves steps) |
| Rational function (polynomial/polynomial) | Quotient rule |
| Negative exponent instead of fraction | Rewrite as x^(-n) and use power rule |

**Tip:** Avoid the quotient rule when the denominator is a monomial:

```
(x³ + 2x) / x²  →  Rewrite as x + 2x^(-1), then differentiate.
```

---

## Common Mistakes

1. **Forgetting the minus sign** in the quotient rule numerator.
2. **Reversing the order** — it's f'g - fg', not fg' - f'g.
3. **Dividing instead of squaring** the denominator.

---

## Exercises

**Exercise 1.** Differentiate using the product rule:
- (a) f(x) = (x² + 3)(2x - 1)
- (b) g(x) = x^4 · ln x
- (c) h(x) = (√x + 1)(x - √x)

**Exercise 2.** Differentiate using the quotient rule:
- (a) f(x) = (x² - 1) / (x² + 1)
- (b) g(x) = e^x / x²
- (c) h(x) = sin x / x  *(the sinc function)*

**Exercise 3.** Find all x where the tangent to y = x / (x² + 1) is horizontal.

<details>
<summary>Solutions</summary>

**1(a):** f'(x) = 2x(2x-1) + (x²+3)(2) = 4x² - 2x + 2x² + 6 = 6x² - 2x + 6

**1(b):** g'(x) = 4x³ ln x + x^4 · (1/x) = 4x³ ln x + x³ = x³(4 ln x + 1)

**1(c):** h'(x) = (1/(2√x))(x - √x) + (√x + 1)(1 - 1/(2√x))
         = (√x - 1)/2 + √x - 1/2 + 1 - 1/(2√x) = (3√x)/2 - 1/(2√x)

**2(a):** f'(x) = [2x(x²+1) - (x²-1)(2x)] / (x²+1)² = 4x / (x²+1)²

**2(b):** g'(x) = [e^x · x² - e^x · 2x] / x^4 = e^x(x-2) / x^3

**2(c):** h'(x) = (x cos x - sin x) / x²

**3.** y' = [(x²+1) - x(2x)] / (x²+1)² = (1 - x²)/(x²+1)². Set = 0: 1 - x² = 0 → x = ±1.

</details>

---
[← Previous: Basic Differentiation Rules](02-basic-differentiation-rules.md) | [Back to chapter index](README.md) | [Next: Chain Rule →](04-chain-rule.md)
