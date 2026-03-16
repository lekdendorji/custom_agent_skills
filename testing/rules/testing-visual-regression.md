---
title: Visual Regression Requires Strict Baseline Discipline
impact: MEDIUM
impactDescription: Without discipline, visual tests become flaky and get disabled within a month
tags: testing, visual-regression, playwright, screenshots, baseline
---

## Visual Regression Requires Strict Baseline Discipline

Playwright's `toHaveScreenshot()` is the production way to catch visual regressions — automated, runs in CI. But without strict discipline around viewports, data, animations, and fonts, screenshots differ between runs for reasons unrelated to code changes. Teams disable flaky visual tests within a month.

**Only add when explicitly requested — don't add by default.**

**Incorrect (no discipline — flaky screenshots):**

```typescript
test('dashboard looks correct', async ({ page }) => {
  await page.goto('/dashboard');
  // No fixed viewport — uses browser default
  // No frozen time — dates change every day
  // No disabled animations — captures mid-transition
  // No wait for stability — captures loading state
  await expect(page).toHaveScreenshot('dashboard.png');
});
```

**Correct (deterministic, stable screenshots):**

```typescript
// playwright.config.ts
export default defineConfig({
  projects: [
    { name: 'desktop', use: { viewport: { width: 1280, height: 720 } } },
    { name: 'mobile', use: { viewport: { width: 375, height: 667 } } },
  ],
  use: { reducedMotion: 'reduce' },
});

// e2e/dashboard.spec.ts
test('dashboard renders correctly', async ({ page }) => {
  // Freeze time
  await page.clock.setFixedTime(new Date('2025-01-15T10:00:00Z'));

  // Mock API for deterministic data
  await page.route('**/api/**', route => route.fulfill({
    status: 200,
    body: JSON.stringify(DASHBOARD_FIXTURE),
  }));

  // Kill JS animations
  await page.addStyleTag({
    content: '*, *::before, *::after { transition: none !important; animation: none !important; }'
  });

  await page.goto('/dashboard');

  // Wait for content stability
  await page.waitForSelector('[data-testid="dashboard-loaded"]');

  await expect(page).toHaveScreenshot('dashboard-loaded.png', {
    animations: 'disabled',
    maxDiffPixelRatio: 0.01,
  });
});
```

### Baseline Rules

1. **Fixed viewports** — define in `playwright.config.ts`, never use browser default
2. **Deterministic data** — freeze time, mock APIs, no random IDs
3. **Disabled animations** — `reducedMotion: 'reduce'` + CSS override for JS animations
4. **Wait for stability** — `waitForSelector` before screenshot, not immediately after goto
5. **Single browser** — run visual tests in Chrome only to avoid cross-browser font diffs
6. **CI-only baselines** — generate baselines in CI, not locally (different fonts, DPI, OS rendering)
7. **Intentional updates only** — when a visual test fails, review the diff first. Update baseline only for intended changes, fix code for regressions
