---
title: Every Integration Test Must Cover the Unhappy Path
impact: CRITICAL
impactDescription: Happy-path-only tests miss the bugs users actually hit
tags: testing, errors, edge-cases, msw, integration
---

## Every Integration Test Must Cover the Unhappy Path

A test file that only verifies "it renders data" is incomplete. Users hit errors, empty states, slow responses, and expired sessions. If your tests don't cover these, they're testing the easy case and missing the bugs that actually ship to production.

**Incorrect (happy path only):**

```typescript
describe('OrdersPage', () => {
  it('renders the list of orders', async () => {
    renderWithProviders(<OrdersPage />);
    expect(await screen.findByText('Order #1234')).toBeInTheDocument();
  });
});
// What happens when the API fails? When there are no orders?
// When the user's session expires? This test doesn't know.
```

**Correct (all four states covered):**

```typescript
describe('OrdersPage', () => {
  it('shows loading indicator while fetching', () => {
    renderWithProviders(<OrdersPage />);
    expect(screen.getByRole('status')).toBeInTheDocument();
  });

  it('renders order list after fetch', async () => {
    renderWithProviders(<OrdersPage />);
    expect(await screen.findByText('Order #1234')).toBeInTheDocument();
    expect(screen.queryByRole('status')).not.toBeInTheDocument();
  });

  it('shows empty state when no orders exist', async () => {
    server.use(
      http.get('/api/orders', () => HttpResponse.json([]))
    );
    renderWithProviders(<OrdersPage />);
    expect(await screen.findByText(/no orders yet/i)).toBeInTheDocument();
  });

  it('shows error message when API returns 500', async () => {
    server.use(
      http.get('/api/orders', () =>
        HttpResponse.json({ message: 'Server error' }, { status: 500 })
      )
    );
    renderWithProviders(<OrdersPage />);
    expect(await screen.findByText(/something went wrong/i)).toBeInTheDocument();
  });

  it('shows error on network failure', async () => {
    server.use(
      http.get('/api/orders', () => HttpResponse.error())
    );
    renderWithProviders(<OrdersPage />);
    expect(await screen.findByText(/something went wrong/i)).toBeInTheDocument();
  });
});
```

### Coverage Checklist by Code Type

**Components/Pages that fetch data:** API error (4xx/5xx), empty data, network failure, slow response (`delay()` + `vi.useFakeTimers()`), auth expired (401).

**Forms:** Required fields empty, invalid input, submit success, submit failure (API error with form data preserved), double-click submit (button disabled), boundary values.

**Pure functions:** Normal input, edge cases (empty string, zero, null, undefined), boundary values (max int, long strings, unicode), invalid input (throws or returns error).

**Hooks:** Happy path, error path, rapid state changes (debounce), unmount during async (no memory leak), timer-dependent (`vi.useFakeTimers()`).
