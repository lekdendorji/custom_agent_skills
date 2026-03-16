---
title: Common AI-Generated Test Pitfalls
impact: HIGH
impactDescription: Prevents the specific mistakes LLMs make when writing tests
tags: testing, llm, ai, pitfalls, async, act
---

## Common AI-Generated Test Pitfalls

LLMs make predictable testing mistakes. Self-check against this list before running tests.

### Async Mistakes

**Incorrect:**
```typescript
// Missing await on userEvent
test('submits form', () => {
  const user = userEvent.setup();
  render(<Form />);
  user.click(screen.getByRole('button')); // missing await!
  expect(screen.getByText('Submitted')).toBeInTheDocument();
});

// getBy for async content
test('loads data', () => {
  render(<DataPage />);
  expect(screen.getByText('User data')).toBeInTheDocument(); // data hasn't loaded yet!
});
```

**Correct:**
```typescript
test('submits form', async () => {
  const user = userEvent.setup();
  render(<Form />);
  await user.click(screen.getByRole('button'));
  expect(await screen.findByText('Submitted')).toBeInTheDocument();
});

test('loads data', async () => {
  render(<DataPage />);
  expect(await screen.findByText('User data')).toBeInTheDocument(); // findBy waits
});
```

**Rule:** `getBy` = sync (element exists now). `findBy` = async (element appears after fetch/update). `queryBy` = check absence (`not.toBeInTheDocument()`).

### act() Mistakes

**Incorrect:**
```typescript
// Double-wrapping — userEvent already handles act()
await act(async () => {
  await user.click(button);
});
```

**Correct:**
```typescript
// userEvent wraps act() internally
await user.click(button);

// If you see act() warnings after userEvent, you have an unresolved
// async update — add findBy or waitFor for the expected result
await user.click(button);
expect(await screen.findByText('Result')).toBeInTheDocument();
```

### Mock Mistakes

**Incorrect:**
```typescript
// Wrong MSW handler URL
server.use(
  http.get('/projects', () => HttpResponse.json([])) // missing /api prefix!
);

// Mocking project code instead of network
vi.mock('../hooks/use-data', () => ({ useData: () => mockData }));
```

**Correct:**
```typescript
server.use(
  http.get('/api/projects', () => HttpResponse.json([]))
);
// Let the real hook run, mock the network response
```

### Assertion Mistakes

**Incorrect:**
```typescript
// Text split across DOM nodes — getByText can't find it
// DOM: <p>Total: <span>$100</span></p>
expect(screen.getByText('Total: $100')).toBeInTheDocument(); // fails!

// Using toEqual on DOM elements
expect(element).toEqual(expectedElement);
```

**Correct:**
```typescript
// toHaveTextContent handles split text
expect(screen.getByText('Total:')).toHaveTextContent('Total: $100');

// Use jest-dom matchers
expect(element).toHaveTextContent('$100');
expect(element).toBeVisible();
```

### Quick Reference

| Mistake | Fix |
|---------|-----|
| Missing `await` on `userEvent` | Always `await user.click(...)` |
| `getBy` for async content | Use `findBy` — it waits |
| Double-wrap `act()` with `userEvent` | Remove `act()` — `userEvent` handles it |
| `waitFor` around `getBy` | Use `findBy` instead (cleaner) |
| Wrong MSW URL | Check the real API path in network tab / source code |
| `vi.mock()` on project code | Use MSW at network boundary |
| `toEqual` on DOM | Use jest-dom matchers (`toHaveTextContent`, `toBeVisible`) |
| Split text across nodes | Use `toHaveTextContent` (traverses children) |
| Stale query cache | Fresh `QueryClient` per test with `retry: false` |
| Leaked Zustand state | `store.setState(store.getInitialState())` in `afterEach` |
| Leaked fake timers | `vi.useRealTimers()` in `afterEach` |
