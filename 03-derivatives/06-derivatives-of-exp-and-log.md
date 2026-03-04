# 3.6 — Derivatives of Exponential and Logarithmic Functions

## The Natural Exponential Function

**Theorem:** d/dx [e^x] = e^x

The natural exponential function is the **only** function (up to a constant multiple) that is equal to its own derivative. This remarkable property makes e^x central to differential equations and mathematical modelling.

### Proof Sketch

Using the limit definition and the fact that lim_{h→0} (e^h - 1)/h = 1:

```
d/dx [e^x] = lim_{h→0} [e^(x+h) - e^x] / h
           = lim_{h→0} e^x · (e^h - 1) / h
           = e^x · 1
           = e^x
```

---

## General Exponential Functions

**Theorem:** d/dx [a^x] = a^x ln a   (for a > 0, a ≠ 1)

### Derivation

Write a^x = e^(x ln a) and apply the chain rule:

```
d/dx [e^(x ln a)] = e^(x ln a) · ln a = a^x ln a
```

**Example 1.** d/dx [2^x] = 2^x ln 2

**Example 2.** d/dx [10^x] = 10^x ln 10

**Note:** When a = e, ln e = 1, recovering d/dx[e^x] = e^x.

---

## The Natural Logarithm

**Theorem:** d/dx [ln x] = 1/x   (for x > 0)

### Derivation (using implicit differentiation)

Let y = ln x, so e^y = x. Differentiate both sides with respect to x:

```
e^y · dy/dx = 1
dy/dx = 1/e^y = 1/x
```

### For Negative x

More generally, d/dx [ln|x|] = 1/x for x ≠ 0.

---

## General Logarithms

**Theorem:** d/dx [log_a x] = 1 / (x ln a)

### Derivation

Use the change-of-base formula: log_a x = ln x / ln a

```
d/dx [ln x / ln a] = (1/ln a) · d/dx [ln x] = 1 / (x ln a)
```

---

## Summary Table

| Function | Derivative |
|----------|-----------|
| e^x | e^x |
| a^x | a^x ln a |
| e^(u(x)) | e^(u(x)) · u'(x) |
| ln x | 1/x |
| ln(u(x)) | u'(x) / u(x) |
| log_a x | 1 / (x ln a) |

---

## Worked Examples

**Example 3.** Differentiate f(x) = e^(x²).

Chain rule, inner = x²:
```
f'(x) = e^(x²) · 2x = 2x e^(x²)
```

**Example 4.** Differentiate g(x) = ln(x³ + 5).

Chain rule, inner = x³ + 5:
```
g'(x) = 3x² / (x³ + 5)
```

**Example 5.** Differentiate h(x) = x² e^(-3x).

Product rule:
```
h'(x) = 2x e^(-3x) + x² · (-3)e^(-3x)
       = e^(-3x)(2x - 3x²)
       = xe^(-3x)(2 - 3x)
```

**Example 6.** Differentiate f(x) = ln(sin x).

Chain rule:
```
f'(x) = cos x / sin x = cot x
```

**Example 7.** Differentiate y = 5^(tan x).

Chain rule: a = 5, inner = tan x:
```
dy/dx = 5^(tan x) · ln 5 · sec²x
```

---

## Logarithmic Differentiation

When a function involves products, quotients, or powers that are themselves variable, taking ln of both sides before differentiating can simplify the work dramatically.

### Procedure

1. Write y = f(x)
2. Take ln of both sides: ln y = ln(f(x))
3. Simplify using log laws
4. Differentiate both sides with respect to x (left side uses chain rule: d/dx[ln y] = y'/y)
5. Solve for y' and substitute back

**Example 8.** Differentiate y = x^x.

Direct methods fail because both base and exponent contain x.

```
ln y = ln(x^x) = x ln x

Differentiate both sides:
1/y · y' = ln x + x · (1/x) = ln x + 1

y' = y(ln x + 1) = x^x (ln x + 1)
```

**Example 9.** Differentiate y = [(x+1)^3 (x²+4)] / √(2x-1).

```
ln y = 3 ln(x+1) + ln(x²+4) - (1/2) ln(2x-1)

1/y · y' = 3/(x+1) + 2x/(x²+4) - 1/(2x-1)

y' = y · [3/(x+1) + 2x/(x²+4) - 1/(2x-1)]
```

Substituting y back gives the full answer, but often the factored form is preferred.

---

## The Number e Revisited

The special status of e comes from the definition:

```
e = lim_{n→∞} (1 + 1/n)^n  ≈ 2.71828...
```

It is also characterised as the unique base for which lim_{h→0} (a^h - 1)/h = 1, which is precisely what makes d/dx[e^x] = e^x.

---

## Exercises

**Exercise 1.** Differentiate:
- (a) f(x) = e^(3x+1)
- (b) g(x) = ln(x² - 9)
- (c) h(x) = e^x · ln x
- (d) k(x) = ln(ln x)

**Exercise 2.** Find f'(x) for f(x) = (sin x)^x using logarithmic differentiation.

**Exercise 3.** A population grows as P(t) = P_0 e^(kt). Show that P'(t) = k P(t) — the rate of growth is proportional to the population size.

**Exercise 4.** Differentiate y = log_3(x² + 1).

<details>
<summary>Solutions</summary>

**1(a):** f'(x) = 3e^(3x+1)

**1(b):** g'(x) = 2x / (x²-9)

**1(c):** h'(x) = e^x ln x + e^x/x = e^x(ln x + 1/x)

**1(d):** k'(x) = 1/(ln x) · (1/x) = 1/(x ln x)

**2.** ln y = x ln(sin x); y'/y = ln(sin x) + x · cos x/sin x = ln(sin x) + x cot x
     f'(x) = (sin x)^x [ln(sin x) + x cot x]

**3.** P'(t) = P_0 · k e^(kt) = k · P_0 e^(kt) = k P(t) ✓

**4.** y' = 2x / [(x²+1) ln 3]

</details>

---
[← Previous: Derivatives of Trig Functions](05-derivatives-of-trig-functions.md) | [Back to chapter index](README.md) | [Next: Implicit Differentiation →](07-implicit-differentiation.md)
