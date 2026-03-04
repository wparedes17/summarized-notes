# Chapter 2 — Limits and Continuity

> **Status:** Outline — detailed notes coming soon.

Limits are the foundational concept of calculus. Every derivative and integral is ultimately defined in terms of a limit.

## Topics

1. **Intuitive Idea of a Limit** — approaching a value from left and right
2. **Formal Definition (ε–δ)** — precise mathematical meaning
3. **Limit Laws** — sum, product, quotient, composition rules
4. **One-Sided Limits** — left-hand and right-hand limits
5. **Infinite Limits and Limits at Infinity** — vertical and horizontal asymptotes
6. **Continuity** — definition, types of discontinuity
7. **Intermediate Value Theorem (IVT)**
8. **The Squeeze Theorem**

## Key Definitions (Preview)

**Limit:** We say lim_{x→a} f(x) = L if f(x) can be made arbitrarily close to L by taking x sufficiently close (but not equal) to a.

**Continuity at a point:** f is continuous at a if:
1. f(a) is defined
2. lim_{x→a} f(x) exists
3. lim_{x→a} f(x) = f(a)

## Connection to Derivatives

The derivative is defined as a limit:

```
f'(x) = lim_{h→0} [f(x+h) - f(x)] / h
```

A solid understanding of limits is therefore a prerequisite for Chapter 3.

---
[Back to course index](../README.md)
