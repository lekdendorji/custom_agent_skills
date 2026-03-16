---
title: Mock the Network, Never Your Own Code
impact: HIGH
impactDescription: Prevents tightly-coupled tests that break on every refactor
tags: testing, mocking, msw, vi-mock, anti-patterns
---

## Mock the Network, Never Your Own Code

Mock at the network boundary with MSW. Never use `vi.mock()` on your own project's modules — routers, stores, hooks, utilities, child components. When you mock your own code, you're testing a fantasy version of your app. When you mock the network, you're testing the real app with controlled data.

**Incorrect (mocking project internals):**

```typescript
// Mocking the hook — tests nothing about the real component
vi.mock('../hooks/use-orders', () => ({
  useOrders: () => ({
    data: [{ id: '1', name: 'Order #1' }],
    isLoading: false,
  }),
}));

test('renders orders', () => {
  render(<OrdersPage />);
  expect(screen.getByText('Order #1')).toBeInTheDocument();
});
// If useOrders changes its return shape, this test still passes.
// The real app breaks. The test is useless.

// Mocking child components — skips the actual UI
vi.mock('../components/order-card', () => ({
  OrderCard: ({ order }) => <div>{order.name}</div>,
}));
// Now you're testing a stub, not the real component tree.

// Mocking the router
vi.mock('react-router-dom', async () => ({
  ...(await vi.importActual('react-router-dom')),
  useNavigate: () => mockNavigate,
}));
// Router behavior in tests won't match production.
```

**Correct (mocking at the network boundary):**

```typescript
import { http, HttpResponse } from 'msw';
import { server } from '@/test-utils/server';

test('renders orders from API', async () => {
  server.use(
    http.get('/api/orders', () =>
      HttpResponse.json([
        { id: '1', name: 'Order #1234', total: 99.99 },
      ])
    )
  );

  renderWithProviders(<OrdersPage />);

  expect(await screen.findByText('Order #1234')).toBeInTheDocument();
  expect(screen.getByText('$99.99')).toBeInTheDocument();
});

// Real hook runs. Real components render. Real router works.
// Only the HTTP response is controlled.
```

### What to Mock vs. What to Use Real

| Do NOT mock | Instead use |
|-------------|-----------|
| React Router | `createMemoryRouter` with `initialEntries` |
| Zustand/Redux stores | `store.setState()` / `configureStore()` with test data |
| Project utility functions | Let them run — they're part of the unit under test |
| `useQuery` / `useMutation` | MSW to intercept the HTTP call |
| `fetch` / `axios` / `ky` globally | MSW to intercept specific endpoints |
| Child components | Render the real tree |
| `window.location` / `navigate` | `createMemoryRouter` with `initialEntries` |

**The rule:** If you're writing `vi.mock('...')` for your own project code, you're testing at the wrong level.
