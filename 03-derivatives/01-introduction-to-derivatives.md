# 3.1 — Introduction to Derivatives

## Motivation: The Tangent Line Problem

Consider a curve y = f(x) and a point P = (a, f(a)) on it. What is the slope of the line that just "touches" the curve at P — the **tangent line**?

We can approximate it using a **secant line** through P and a nearby point Q = (a+h, f(a+h)):

```
slope of PQ = [f(a+h) - f(a)] / h
```

As Q slides toward P (i.e. h → 0), the secant line approaches the tangent line. This limiting slope is the **derivative**.

---

## Definition of the Derivative

**Definition:** The derivative of f at the point x = a is

```
f'(a) = lim_{h→0} [f(a+h) - f(a)] / h
```

provided this limit exists.

When we let a vary, we get the **derivative function**:

```
f'(x) = lim_{h→0} [f(x+h) - f(x)] / h
```

### Notation

Multiple equivalent notations are used:

| Notation | Read as |
|----------|---------|
| f'(x) | "f prime of x" |
| dy/dx | "dee y dee x" |
| d/dx [f(x)] | "the derivative of f with respect to x" |
| ẏ | "y dot" (common in physics for time derivatives) |
| D_x f | operator notation |

---

## Computing a Derivative from the Definition

**Example 1.** Find f'(x) for f(x) = x².

**Solution:**

```
f'(x) = lim_{h→0} [(x+h)² - x²] / h
      = lim_{h→0} [x² + 2xh + h² - x²] / h
      = lim_{h→0} [2xh + h²] / h
      = lim_{h→0} (2x + h)
      = 2x
```

Therefore f'(x) = 2x.

---

**Example 2.** Find f'(x) for f(x) = √x.

**Solution:**

Multiply numerator and denominator by the conjugate:

```
f'(x) = lim_{h→0} [√(x+h) - √x] / h
      = lim_{h→0} [√(x+h) - √x] / h · [√(x+h) + √x] / [√(x+h) + √x]
      = lim_{h→0} [(x+h) - x] / [h(√(x+h) + √x)]
      = lim_{h→0} h / [h(√(x+h) + √x)]
      = lim_{h→0} 1 / (√(x+h) + √x)
      = 1 / (2√x)
```

Therefore f'(x) = 1/(2√x), valid for x > 0.

---

## Geometric Interpretation

The derivative f'(a) is the **slope of the tangent line** to y = f(x) at the point (a, f(a)).

**Equation of the tangent line at x = a:**

```
y - f(a) = f'(a)(x - a)
```

**Example 3.** Find the tangent line to f(x) = x² at x = 3.

From Example 1, f'(x) = 2x, so f'(3) = 6 and f(3) = 9.

```
y - 9 = 6(x - 3)
y = 6x - 9
```

---

## Physical Interpretation

If s(t) is the position of an object at time t, then:

- **Average velocity** over [t, t+h]: [s(t+h) - s(t)] / h
- **Instantaneous velocity** at time t: s'(t) = ds/dt

More generally, f'(x) is the **instantaneous rate of change** of f with respect to x.

---

## Differentiability

**Definition:** f is **differentiable at a** if f'(a) exists (i.e. the limit in the definition is finite).

**Theorem:** If f is differentiable at a, then f is continuous at a.

> The converse is **false**: continuity does not imply differentiability.

### Cases Where Differentiability Fails

A function fails to be differentiable at a point if:

1. **Corner:** The left and right derivatives exist but are not equal.
   - Example: f(x) = |x| at x = 0.

2. **Cusp:** The tangent line becomes vertical.
   - Example: f(x) = x^(1/3) at x = 0.

3. **Vertical Tangent:** The derivative is ±∞.

4. **Discontinuity:** The function is not even continuous there.

**Example 4.** Show that f(x) = |x| is not differentiable at x = 0.

```
From the right: lim_{h→0+} [|0+h| - |0|] / h = lim_{h→0+} h/h = 1
From the left:  lim_{h→0-} [|0+h| - |0|] / h = lim_{h→0-} (-h)/h = -1
```

Since the one-sided limits differ, f'(0) does not exist.

---

## Exercises

**Exercise 1.** Use the definition to find f'(x) for:
- (a) f(x) = 3x + 5
- (b) f(x) = x³
- (c) f(x) = 1/x

**Exercise 2.** Find the equation of the tangent line to f(x) = x³ - 2x at x = 1.

**Exercise 3.** At which points is f(x) = |x² - 4| not differentiable? Justify your answer.

<details>
<summary>Solutions</summary>

**1(a):** f'(x) = 3. The function is linear, so the derivative is constant.

**1(b):**
```
lim_{h→0} [(x+h)³ - x³] / h
= lim_{h→0} [3x²h + 3xh² + h³] / h
= lim_{h→0} (3x² + 3xh + h²) = 3x²
```

**1(c):**
```
lim_{h→0} [1/(x+h) - 1/x] / h
= lim_{h→0} [x - (x+h)] / [xh(x+h)]
= lim_{h→0} -h / [xh(x+h)]
= lim_{h→0} -1 / [x(x+h)] = -1/x²
```

**2.** f'(x) = 3x² - 2, f'(1) = 1, f(1) = -1. Tangent: y + 1 = 1(x - 1), i.e. y = x - 2.

**3.** x² - 4 = 0 at x = ±2. At these points, |x² - 4| has a corner (V-shape), so it is not differentiable at x = -2 and x = 2.

</details>

---
[Back to chapter index](README.md) | [Next: Basic Differentiation Rules →](02-basic-differentiation-rules.md)
