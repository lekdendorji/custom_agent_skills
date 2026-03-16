# Sections

This file defines all sections, their ordering, impact levels, and descriptions.
The section ID (in parentheses) is the filename prefix used to group rules.

---

## 1. Test Selection & Depth (testing-risk, testing-error)

**Impact:** CRITICAL
**Description:** Determines what to test and how deeply. Risk-based selection ensures highest-value code gets the most thorough coverage. Error coverage ensures tests don't stop at the happy path.

## 2. Test Quality (testing-mock, testing-isolation, testing-llm)

**Impact:** HIGH
**Description:** Patterns that prevent common testing mistakes — mocking too deep, leaking state between tests, and AI-specific pitfalls that produce tests which pass but verify nothing.

## 3. Infrastructure & Visual (testing-infra, testing-visual)

**Impact:** MEDIUM
**Description:** Correct setup for Vitest, MSW, and Playwright in React + Vite projects. Visual regression baselines with strict discipline to prevent flaky screenshots.
