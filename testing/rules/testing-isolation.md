---
title: Every Test Must Be Fully Isolated
impact: HIGH
impactDescription: Prevents flaky tests caused by leaked state between tests
tags: testing, isolation, cleanup, flaky-tests, setup
---

## Every Test Must Be Fully Isolated

A test that passes alone but fails when run with others is a sign of leaked state. Every test must create fresh instances and clean up after itself. Shared QueryClients, unreset MSW handlers, and lingering Zustand state are the top three causes of flaky test suites.

**Incorrect (shared state leaking between tests):**

```typescript
// Shared QueryClient — cache from test 1 bleeds into test 2
const queryClient = new QueryClient();

function renderApp(ui: React.ReactElement) {
  return render(
    <QueryClientProvider client={queryClient}>{ui}</QueryClientProvider>
  );
}

test('loads user profile', async () => {
  renderApp(<ProfilePage />);
  expect(await screen.findByText('Jane')).toBeInTheDocument();
  // queryClient now has cached user data
});

test('shows loading state', () => {
  renderApp(<ProfilePage />);
  // FLAKY: might show cached data from previous test instead of loading
  expect(screen.getByRole('status')).toBeInTheDocument();
});
```

**Correct (fresh state per test):**

```typescript
function renderWithProviders(ui: React.ReactElement) {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });
  return render(
    <QueryClientProvider client={queryClient}>{ui}</QueryClientProvider>
  );
}

// MSW cleanup — in vitest.setup.ts or test file
beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

// Zustand cleanup — reset to initial state
afterEach(() => {
  useAuthStore.setState(useAuthStore.getInitialState());
});

// Timer cleanup
afterEach(() => {
  vi.useRealTimers();
});

test('loads user profile', async () => {
  renderWithProviders(<ProfilePage />);
  expect(await screen.findByText('Jane')).toBeInTheDocument();
});

test('shows loading state', () => {
  renderWithProviders(<ProfilePage />);
  // Fresh QueryClient — no cached data, loading state shows correctly
  expect(screen.getByRole('status')).toBeInTheDocument();
});
```

### Isolation Checklist

| State source | Cleanup | When |
|-------------|---------|------|
| QueryClient | Fresh instance per `renderWithProviders` call | Every test |
| MSW handlers | `server.resetHandlers()` | `afterEach` |
| Zustand stores | `store.setState(store.getInitialState())` | `afterEach` |
| Fake timers | `vi.useRealTimers()` | `afterEach` |
| DOM | Automatic via Testing Library | Automatic |

Set `retry: false` on the test QueryClient — prevents slow retries during tests and makes failures immediate.
