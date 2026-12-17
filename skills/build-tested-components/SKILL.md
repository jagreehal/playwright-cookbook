---
name: build-tested-components
description: >-
  Co-designs accessible markup with its tests: role-first selectors plus a
  two-tier matrix (Vitest browser mode + Playwright/axe). Use this skill when building a
  component or feature with tests, hardening testability, or adding coverage.
  Do not use for locator priority alone (playwright-locators) or test-id
  policy (playwright-testid-strategy).
---

# Build Tested Components

A component and its tests are one design problem, not two. If you write the markup first and bolt tests on after, you reach for `data-testid` to find the `<div>` you should have made a `<button>`, and the test passes while the component is unreachable by keyboard or screen reader. Co-design instead: choose the accessible markup so a **role-first query** locates every element, then the same query that drives the test proves a real user could do the same thing. A passing role query is a free accessibility assertion. A passing test id tells you a string exists in the DOM and nothing else.

This skill produces two things together: an accessible component, and a thorough two-tier test suite for it. "Thorough" is defined by the coverage matrix below — not "more `expect`s", but one test per affordance, state, and failure the component actually has.

## Critical rules

- Design the accessible surface before JSX. If an element has no user-facing handle, that is a markup bug, not a test-id reason.
- Run both tiers and the type check. A suite you describe but do not run is not done.

## Workflow

1. Doctor the consuming repo: find component test runner (Vitest/Jest), Playwright config, and existing component/page objects.
2. **Design the accessible surface first.** Before writing JSX, list how a user reaches each element: a button by its name, a field by its label, a region by its heading, a status by its live region. This list *is* your selector list.
3. **Build with semantic elements.** Real `<button>`, `<form>`, `<label htmlFor>`, landmarks, `role="status"`/`"alert"`. Icon-only controls get `aria-label`.
4. **Centralize selectors** in a component/page object so specs read as behaviour.
5. **Write component-tier tests** in Vitest Browser Mode covering the matrix. If the repo has Storybook, stories show states and tests own the claims (see "Stories and tests").
6. **Write an e2e journey** plus an `axe` pass on the rendered surface.
7. Validate: run both tiers and the type check (see below).

## Author for the Locator Priority

Build so the highest-priority locator that uniquely identifies an element actually works. Falling down this list is a signal to fix markup, not to skip a rung.

| # | Query | Element | If it fails, the fix is |
|---|---|---|---|
| 1 | `getByRole(role, { name })` | buttons, links, headings, fields, dialogs, lists, landmarks | make it a real semantic element with an accessible name |
| 2 | `getByLabel(text)` | form fields | tie a `<label htmlFor>` (or `aria-label`) to the input |
| 3 | `getByText(text)` | static copy, status messages | — (good for non-interactive content only) |
| 4 | `getByTestId(id)` | genuinely unsemantic UI, or a stable contract for dynamic/localized/repeated/3rd-party cases | give it a reason (see "Test IDs") |

Reach for `getByTestId` only after the user-facing options genuinely run out. A test id on a button instead of an accessible name hides an accessibility bug — fix the button.

## The Coverage Matrix — "more tests, but the right ones"

For each component, write a test for every row that applies. This is the checklist that turns "I added a test" into real coverage.

| Dimension | Test |
|---|---|
| **Renders** | default render exposes the expected roles/labels/headings |
| **Each affordance** | every button/link/field is reachable by role+name and does its job (`onX` fires with the right args) |
| **Each state** | loading, empty, success, and **error** each render and are announced (`role="status"`/`alert`) |
| **Async** | after the awaited action, the result appears via a live region the test reads the way a user is told |
| **Keyboard** | tab order and Enter/Space/Escape work on interactive elements (real `<button>`/`<form>` give this for free; verify it) |
| **Repeated items** | each row is selectable by a per-item accessible name, not by index; reorder doesn't break the query |
| **Negative / a11y proof** | the role/label query that *should* find an element is asserted present — and against any "bad"/legacy markup, asserted **absent** (`queryByRole(...)` → `null`). This is the test that catches the accessibility regression a test id would hide. |
| **Edge cases** | boundary props (zero items, long text, disabled, validation failure) render without breaking the contract; a rule that holds for any input is a property |

The negative/a11y proof row is the one base agents skip. Include it: it is what makes the suite catch the bug that matters.

## Component-Tier Example (Vitest Browser Mode)

Run component tests in a real browser with Vitest Browser Mode and `vitest-browser-react` (or the package for your framework). The same Chromium the user runs gives you real focus, layout, CSS and events, which jsdom only simulates. If the repository already runs jsdom with Testing Library, keep its runner; the rules below still apply. One claim per test, so a red test names what broke.

```tsx
import { expect, test, vi } from 'vitest'
import { page } from 'vitest/browser'
import { render } from 'vitest-browser-react'
import { LoginForm } from './LoginForm'
import { validUser } from './LoginForm.test-data'

test('submits with the credentials a user could actually enter', async () => {
  const onSubmit = vi.fn()
  await render(<LoginForm onSubmit={onSubmit} />)

  // The selectors that find it also prove a user could.
  await page.getByLabelText('Email address').fill(validUser.email)
  await page.getByLabelText('Password').fill(validUser.password)
  await page.getByRole('button', { name: 'Sign in' }).click()

  expect(onSubmit).toHaveBeenCalledWith(validUser)
})

test('the error state is announced, not just shown', async () => {
  await render(<LoginForm onSubmit={() => { throw new Error('bad creds') }} />)

  await page.getByRole('button', { name: 'Sign in' }).click()

  // role="alert" / role="status": the test reads it the way a screen reader announces it.
  await expect.element(page.getByRole('alert')).toMatchTextContent(/invalid/i)
})
```

`expect.element` retries until the assertion holds, so there is no `findBy` and no manual wait. In Vitest 5, `toHaveTextContent` matches the whole text; use `toMatchTextContent` for part of it.

When you also keep a deliberately broken variant, prove the role query fails against it. That failing lookup *is* the accessibility test:

```tsx
await render(<LoginFormBad />)
await expect.element(page.getByRole('button', { name: 'Sign in' })).not.toBeInTheDocument() // it is a <div>
await expect.element(page.getByLabelText('Email address')).not.toBeInTheDocument() // placeholder, not a label
```

Render the real children. A `vi.mock` on a child component tests a tree that never runs in production and ties the test to which file imports which. A component that needs isolating takes its data and handlers as props.

### When a rule holds for any input, state it as a property

A named example checks one case. A property states a rule and lets fast-check search for a case that breaks it. Render inside `asyncProperty` and unmount before the next run; a few dozen runs in the browser take about a second:

```tsx
import { assert, asyncProperty, stringMatching } from 'fast-check'

test('any failed call keeps its error text hidden until you open it', async () => {
  await assert(
    asyncProperty(stringMatching(/^[A-Z][a-z]{3,10}( [a-z]{2,10}){1,4}$/), async (errorText) => {
      const screen = await render(<ToolCard state="error" errorText={errorText} />)

      await expect.element(screen.getByText(errorText)).not.toBeVisible()
      await screen.getByRole('button', { name: /error/i }).click()
      await expect.element(screen.getByText(errorText)).toBeVisible()
      await screen.unmount()
    }),
    { numRuns: 25 },
  )
})
```

A named test that only checks the text after the click passes when the details open by default; this property fails. Add `fast-check` to `optimizeDeps.include` in the browser test config, or Vite discovers it mid-run and reloads the page.

### Stories and tests

If the repository uses Storybook, split the work by file:

| File | Holds | Never holds |
|---|---|---|
| `Thing.stories.tsx` | states a person opens; a `play` only to reach a state | `expect` |
| `Thing.test.tsx` | every claim, and every step to reach its state | an import of the stories |
| `Thing.test-data.ts` | the data the stories and the tests both use | assertions, test helpers |

Keep test data out of the app with `no-restricted-imports` on `**/*.test-data` for every file that is not a story, a test or test data. The number of stories does not grow with the number of tests: a sidebar listing behaviours ("search ignores whitespace") is full of tests posing as stories.

## E2E-Tier Example (Playwright + axe)

Real browser, real DOM, the full journey, plus an accessibility lint. Use web-first assertions (`await expect(...)`) — they auto-wait. Never `waitForTimeout` as synchronization.

```ts
import { test, expect } from '@playwright/test'
import AxeBuilder from '@axe-core/playwright'

test('a user signs in and lands on the dashboard', async ({ page }) => {
  await page.goto('/login')
  await page.getByLabel('Email address').fill('jag@example.com')
  await page.getByLabel('Password').fill('hunter2')
  await page.getByRole('button', { name: 'Sign in' }).click()
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible()
})

test('the sign-in form has no serious accessibility violations', async ({ page }) => {
  await page.goto('/login')
  const results = await new AxeBuilder({ page }).include('form[aria-label="Sign in"]').analyze()
  const serious = results.violations.filter((v) => v.impact === 'serious' || v.impact === 'critical')
  expect(serious).toEqual([])
})
```

axe and role queries catch **different** bugs — a placeholder satisfies axe's name computation but `getByLabel` still finds nothing, and a user loses that placeholder the moment they type. Keep both; neither alone is enough.

## Decision Rules: Which Tier

- **Default a behaviour to the component tier.** It is faster, isolates one query, and shows a pass/fail in milliseconds. Most affordance/state/edge-case rows of the matrix live here.
- **Promote to e2e** when the test needs the whole application: multi-page journeys, routing, page loads, third-party iframes, a real server, or an `axe` pass on the routed page. Focus, layout and keyboard on one component stay at the component tier, which already runs in a real browser. One e2e journey per feature is usually enough; do not re-test every prop permutation in the browser.
- **Run axe once per surface** at the e2e tier, scoped with `.include(...)` to the component under test.

## Centralize Selectors

Inline selectors in dozens of tests are the real maintenance pain — solve it with an object, not by making everything a test id. The abstraction choice and the selector choice are separate.

```ts
class LoginPage {
  constructor(private readonly page: Page) {}
  email() { return this.page.getByLabel('Email address') }
  signIn() { return this.page.getByRole('button', { name: 'Sign in' }) }
  // If the copy later becomes A/B-tested, swap THIS line to a test id. The spec never changes.
}
```

Component objects (Playwright) root every locator at a container `Locator` so they nest and repeat; page objects own navigation. Specs construct nothing directly when fixtures wire them.

## Test IDs: Every One Carries a Reason

A test id is a fallback for the test contract, not permission to skip roles, labels, names, focus, or keyboard support. It earns its place only for:

- copy product/marketing changes on purpose (A/B-tested CTAs)
- localized text from a CMS/experiment the test should not mirror
- repeated items a user-facing name cannot disambiguate — keyed on a **stable business id** (`product-card-wool-socks`, `line-item-SKU-8472`), never `item-2` or a DB primary key
- third-party widgets whose DOM you do not own — after giving the wrapper *you* own a role and name
- structural/legacy hooks with no useful role, as a scope to assert real content inside

Name it by meaning, kebab-case: `checkout-primary-action`, not `btn-1` or `blue-wrapper-v2`. When you select by a test id because the copy is dynamic, assert the copy *separately* on the same element so the wording stays under test.

## Anti-Patterns

| Anti-pattern | Failure mode | Fix |
|---|---|---|
| `<div onClick>` + `getByTestId` | green test, unreachable by keyboard/SR | real `<button>`, found by `getByRole` |
| Writing tests after markup is frozen | test ids paper over a11y gaps | design the selector list before the JSX |
| Only happy-path tests | error/empty/loading states ship broken | one test per state row of the matrix |
| Skipping the negative/a11y proof | accessibility regressions pass silently | assert the role query is present (and absent on bad markup) |
| `data-testid` on a semantic element | a11y rots while tests stay green | give it an accessible name; let `getByRole` find it |
| Index selectors (`add-2`, `nth(3)`) for repeated rows | breaks on reorder/reseed | per-item accessible name, or a stable-id test id |
| `waitForTimeout` as sync | flaky, slow | web-first `await expect(...)` auto-waits |
| `expect()` inside a page/component object | failures hide the real check | objects expose locators; specs assert |
| Re-testing every prop in the e2e suite | slow suite, duplicated coverage | props at the component tier, one journey at e2e |
| `vi.mock` on a child component | tests a tree that never ships | render real children; pass data and handlers as props |
| `expect` inside a story's `play` | the catalogue becomes a test suite nobody reads as one | `play` reaches the state; the claim goes in `.test.tsx` |
| A test that imports its stories | the test depends on Storybook setup and reads across files | share data through `*.test-data.ts`; the test takes its own steps |
| Describing tests you never ran | unknown if it's green | run both tiers + typecheck, paste output |

## Validation

After building, prove it:

1. **Run the component tier** (your component-test command, e.g. `vitest run`), the **e2e tier** (your Playwright command, e.g. `playwright test`), and the **type check** (your typecheck command). Paste the passing counts. Use the script names this project actually defines — do not assume `test:e2e`/`typecheck` exist.
2. **Coverage check:** every applicable matrix row has a test, including the negative/a11y proof and at least one error/empty state.
3. **Selector check:** no `getByTestId` without a one-line reason from the "Test IDs" list; no CSS/`nth` selector standing in for a filter or accessible name.
4. **a11y check:** an `axe` pass on the new surface, scoped with `.include(...)`, with zero serious/critical violations.

## Cross-References

Authoritative docs to verify specifics against (prefer these over blog posts):

- Vitest Browser Mode: <https://vitest.dev/guide/browser/>.
- Testing Library query priority and `getByRole`/`getByLabel` (the same priority applies to Vitest's locators): <https://testing-library.com/docs/queries/about/#priority>.
- fast-check properties: <https://fast-check.dev/>.
- Playwright locators and the `getByRole`-first model: <https://playwright.dev/docs/locators>.
- Playwright web-first (auto-waiting) assertions: <https://playwright.dev/docs/test-assertions>.
- `@axe-core/playwright` accessibility scanning: <https://playwright.dev/docs/accessibility-testing>.
- ARIA roles and accessible-name computation: <https://www.w3.org/TR/wai-aria-1.2/> and <https://www.w3.org/TR/accname-1.2/>.
