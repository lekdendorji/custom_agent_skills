---
title: Vitest, MSW, and Playwright Setup for React + Vite
impact: MEDIUM
impactDescription: Correct infrastructure setup prevents hours of debugging config issues
tags: testing, vitest, msw, playwright, setup, config
---

## Vitest, MSW, and Playwright Setup for React + Vite

Set up testing infrastructure incrementally — only install what you need right now. The most common setup mistake is importing `vite.config.ts` into `vitest.config.ts`, which breaks because framework-mode Vite plugins (Cloudflare, React Router dev, SSR) are incompatible with jsdom.

### Tier 1 — Base (any test)

**Install:**
```bash
{pm} add -D vitest @vitest/coverage-v8 @testing-library/react @testing-library/user-event @testing-library/jest-dom jsdom
```

**`vitest.config.ts`** — standalone, do NOT extend `vite.config.*`:

```typescript
// Incorrect — breaks with framework plugins
import config from './vite.config';
export default mergeConfig(config, { test: { environment: 'jsdom' } });

// Correct — standalone config
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'jsdom',
    setupFiles: ['./vitest.setup.ts'],
    globals: true,
  },
  resolve: {
    alias: {
      // Replicate ONLY path aliases from tsconfig.json
      '~/': new URL('./app/', import.meta.url).pathname,
      '@myorg/ui/': new URL('./packages/ui/', import.meta.url).pathname,
    },
  },
});
```

**`vitest.setup.ts`:**
```typescript
import '@testing-library/jest-dom/vitest';
```

**`renderWithProviders` helper** — adapt to discovered stack:
```typescript
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { render } from '@testing-library/react';
import { createMemoryRouter, RouterProvider } from 'react-router-dom';

export function renderWithProviders(
  ui: React.ReactElement,
  { route = '/' } = {}
) {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });

  // Adapt wrapper to your project's providers
  return render(
    <QueryClientProvider client={queryClient}>
      {ui}
    </QueryClientProvider>
  );
}
```

### Tier 2 — MSW (when testing API-calling code)

```bash
{pm} add -D msw
```

See `testing-strategy` rule `testing-msw-handlers` for handler organization patterns.

### Tier 3 — Playwright (when E2E requested)

```bash
{pm} add -D @playwright/test
{pm-exec} playwright install
```

See `testing-strategy` rule `testing-e2e-critical-paths` for config and scope guidance.

### Auto-Discovery Before Setup

Detect package manager by lock file (`pnpm-lock.yaml` → pnpm, `yarn.lock` → yarn, `bun.lockb` → bun, `package-lock.json` → npm). Read `tsconfig.json` for path aliases. Check `.claude/settings.json` for PostToolUse formatter hooks (skip manual formatting if hook handles it). In monorepos, install `vitest` at root, DOM deps only where React components exist.
