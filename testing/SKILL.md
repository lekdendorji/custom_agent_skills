---
name: testing
description: Use when writing tests, adding test coverage, setting up testing infrastructure (Vitest, MSW, Playwright), reviewing test quality, debugging flaky or failing tests, or deciding what to test for a React + Vite feature. Also triggers on /testing command.
---

# React Testing

Production testing guide for React + Vite applications. Vitest, Testing Library, MSW, Playwright. Contains 7 rules across 3 categories. Philosophy: risk-based test selection, test user behavior, mock the network not the code.

## Related Skills

| Skill | Relationship | Required? | What it covers |
|-------|-------------|-----------|----------------|
| `testing-strategy` | **Companion** — read first | Recommended | 6 rules: integration-first, user behavior, MSW handlers, component boundaries, E2E scope, unit testing |
| `react-best-practices` | **Optional enhancement** | No | Vercel's 62 performance rules — improves production code quality, not test code. Install: `npx skills add vercel-labs/agent-skills` |
| `composition-patterns` | **Optional enhancement** | No | Vercel's component architecture patterns. Install: `npx skills add vercel-labs/agent-skills` |

This skill is **fully standalone** — all 7 rules work without any other skill installed. `testing-strategy` adds foundational patterns (what to test, at what level). The Vercel skills improve the production code being tested, not the tests themselves. If unavailable, skip silently.

## When to Apply

- Writing new tests or adding coverage
- Setting up testing infrastructure (Vitest, MSW, Playwright)
- Deciding test priority for a feature
- Reviewing tests for quality
- Adding visual regression testing

## Rule Categories by Priority

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Test Selection & Depth | CRITICAL | `testing-` |
| 2 | Test Quality | HIGH | `testing-` |
| 3 | Infrastructure & Visual | MEDIUM | `testing-` |

## Quick Reference

### 1. Test Selection & Depth (CRITICAL)

- `testing-risk-selection` - Prioritize tests by business risk, not code type
- `testing-error-coverage` - Every integration test must cover the unhappy path

### 2. Test Quality (HIGH)

- `testing-mock-boundaries` - Mock the network (MSW), never your own code
- `testing-isolation` - Every test must be fully isolated — no shared state
- `testing-llm-mistakes` - Common AI-generated test pitfalls and how to avoid them

### 3. Infrastructure & Visual (MEDIUM)

- `testing-infra-setup` - Vitest, MSW, Playwright setup for React + Vite projects
- `testing-visual-regression` - Playwright screenshot baselines with strict discipline

## How to Use

Read individual rule files for detailed explanations and code examples:

```
rules/testing-risk-selection.md
rules/testing-mock-boundaries.md
```

Each rule file contains:
- Brief explanation of why it matters
- Incorrect code example with explanation
- Correct code example with explanation
- Additional context and references

## Workflow

```
1. Read source code + imports + error handling
2. Risk assessment → "what breaks if this fails?" (see testing-risk-selection)
3. Classify code type → pick approach (see testing-strategy rules)
4. Write tests → run → fix (max 3 attempts)
5. On 3 failures → structured diagnosis: exact error, attempts, root cause, next step
```

## Auto-Discovery (before writing any test)

Read project config to learn conventions. No hardcoded assumptions.

| Check | What it reveals |
|-------|----------------|
| Lock file | Package manager (`pnpm`/`bun`/`yarn`/`npm`) |
| `tsconfig.json` | Path aliases for vitest config |
| `vite.config.*` | Plugins to EXCLUDE from vitest (framework/SSR plugins break jsdom) |
| `biome.json` / `.eslintrc.*` | Formatter to run after creating tests |
| `.claude/settings.json` | PostToolUse hooks — skip manual formatting if hook handles it |
| Existing test files | Follow good patterns, flag bad ones (don't refactor — note for later) |

## MCP (Optional Agent Aid)

MCP tools (Preview, Chrome DevTools) help study components visually before writing tests. Not a test layer — can't run in CI. Silently check availability; if unavailable, skip without prompting. All real assertions use jest-dom and Testing Library.
