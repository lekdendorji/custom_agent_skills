---
title: Prioritize Tests by Business Risk, Not Code Type
impact: CRITICAL
impactDescription: Ensures highest-value code gets deepest test coverage
tags: testing, risk, prioritization, strategy
---

## Prioritize Tests by Business Risk, Not Code Type

Before asking "what kind of code is this?" ask "what breaks if this fails in production?" A simple formatting function used in checkout is higher priority than a complex hook used in a settings page. Risk determines test depth — how many error paths to cover, whether E2E is needed, how thorough the boundary testing should be.

**Incorrect (testing by code type — same depth for everything):**

```typescript
// utils/format-currency.test.ts — used in checkout, but treated as a simple util
test('formats currency', () => {
  expect(formatCurrency(100)).toBe('$100.00');
});
// One happy-path test. No edge cases. This function calculates what users pay.

// hooks/use-theme-toggle.test.ts — settings page only, but tested thoroughly
test('toggles light to dark', () => { /* ... */ });
test('toggles dark to light', () => { /* ... */ });
test('persists to localStorage', () => { /* ... */ });
test('reads initial value from localStorage', () => { /* ... */ });
test('handles missing localStorage', () => { /* ... */ });
// Five tests for a theme toggle. Zero tests for the payment amount formatter.
```

**Correct (testing by risk — deepest coverage where it matters most):**

```typescript
// utils/format-currency.test.ts — 🔴 Revenue risk: used in checkout
test.each([
  [0, '$0.00'],
  [100, '$100.00'],
  [99.999, '$100.00'],        // rounding
  [0.001, '$0.00'],           // small amounts
  [999999.99, '$999,999.99'], // large amounts
  [-50, '-$50.00'],           // refunds
])('formatCurrency(%s) => %s', (input, expected) => {
  expect(formatCurrency(input)).toBe(expected);
});

test('throws on NaN input', () => {
  expect(() => formatCurrency(NaN)).toThrow();
});

test('throws on Infinity', () => {
  expect(() => formatCurrency(Infinity)).toThrow();
});

// hooks/use-theme-toggle.test.ts — 🟢 DX risk: skip unit test
// Covered by settings page integration test. Not worth its own test file.
```

### Risk Tiers

| Risk | What breaks | Test depth |
|------|------------|------------|
| 🔴 **Revenue** | Money, purchases, pricing | Full integration + E2E. Every error path. Boundary values. |
| 🔴 **Auth** | Sessions, permissions, access | Integration + E2E. Expired tokens, invalid creds, unauthorized. |
| 🟠 **Data Integrity** | User data, form saves | Integration. Validation errors, API failures, rollbacks. |
| 🟠 **Navigation** | Users can't reach features | Integration. 404s, auth redirects, deep links, query params. |
| 🟡 **User Trust** | Visual quality, perceived reliability | Integration for states. Visual regression for layouts. |
| 🟡 **Display** | Data shown wrong | Unit for formatters. Integration to verify in context. |
| 🟢 **DX** | Internal utilities | Unit only if 3+ code paths. Otherwise skip. |

### How to Apply

1. Read the source code
2. Ask: "If this breaks in production, what happens to the user?"
3. Find the risk tier
4. The tier tells you: test depth, error path coverage, whether E2E is needed

**Risk × Code Type = Test Plan.** A 🔴 feature/page gets full integration + every error path + E2E. A 🟢 pure function gets basic unit tests.
