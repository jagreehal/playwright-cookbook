---
name: playwright-network-mocking
description: >-
  Controls network responses so Playwright tests depend on your code, not the
  internet. Use this skill when mocking APIs, recording HAR files, or deciding
  mock vs real backend. Do not use for WebMCP tool doubles
  (playwright-webmcp) or flake diagnosis after the network is already
  controlled (playwright-reliability).
---

# Playwright Network Mocking

A test that depends on someone else's server flakes when their server flakes. To fix that, control the network: stub the responses your test needs and let the real ones through where it matters, so an upstream outage never causes a red CI run.

This skill covers `page.route()` (the workhorse), `fulfill` shortcuts, HAR record/replay, and the judgement of when to mock and when not to.

## Critical rules

- Set routes before `page.goto()`. The first request already fired otherwise.
- Mock third parties by default. Do not mock the thing you are testing.
- Use `json:` on `fulfill`. Do not stringify by hand.

## Workflow

1. Doctor the consuming repo: find existing `page.route` / HAR usage, which APIs the test hits, and how specs import `test`.
2. Add or tighten routes for the case at hand. Prefer a fixture for cross-cutting third-party blocks.
3. Validate with `npx playwright test` on the focused spec. Confirm the mocked URL is not still going to the network (trace or `page.on('request')`).

## The Workhorse: `page.route()`

`page.route()` intercepts requests matching a URL pattern. Inside the handler, you decide what to do: fulfill with a stubbed response, modify the request, abort it, or pass it through.

```ts
test('shows the mocked user list', async ({ page }) => {
  await page.route('**/api/users', route =>
    route.fulfill({
      status: 200,
      contentType: 'application/json',
      body: JSON.stringify([{ id: 1, name: 'Alice' }, { id: 2, name: 'Bob' }]),
    })
  );

  await page.goto('/users');
  await expect(page.getByRole('row')).toHaveCount(3);   // header + 2
});
```

The `**` is a glob; `*` matches a single path segment. You can also pass a `RegExp` or a predicate function for more control.

## Fulfill Shortcuts

`route.fulfill()` accepts a `json` shortcut so you don't have to stringify by hand.

```ts
await page.route('**/api/users', route => route.fulfill({ json: users }));

// 404 with a body
await page.route('**/api/missing', route =>
  route.fulfill({ status: 404, json: { error: 'Not found' } })
);

// 500 to test error states
await page.route('**/api/users', route =>
  route.fulfill({ status: 500, json: { error: 'Server exploded' } })
);

// Network failure
await page.route('**/api/users', route => route.abort('failed'));
```

## Conditional Routing

Match on more than the URL (method, headers, body) by inspecting `route.request()`.

```ts
await page.route('**/api/users', route => {
  const req = route.request();

  if (req.method() === 'POST') {
    const body = req.postDataJSON();
    if (body.email === 'taken@test.dev') {
      return route.fulfill({ status: 409, json: { error: 'Email taken' } });
    }
    return route.fulfill({ status: 201, json: { id: 'new-id', ...body } });
  }

  if (req.method() === 'GET') {
    return route.fulfill({ json: [{ id: 1, name: 'Alice' }] });
  }

  return route.continue();
});
```

`route.continue()` lets the request proceed to the real backend. Use it as the default when you only want to mock specific cases.

## Modifying Real Requests and Responses

You don't have to fake the whole response. You can let the real request through and modify either the request or the response.

```ts
// Add a header to the request
await page.route('**/api/**', route => {
  const headers = { ...route.request().headers(), 'X-Test-Mode': 'true' };
  route.continue({ headers });
});

// Modify the response from the real server
await page.route('**/api/feature-flags', async route => {
  const response = await route.fetch();
  const json = await response.json();
  json.experiments.newCheckout = true;          // override one flag
  await route.fulfill({ response, json });
});
```

## Mocking External Dependencies

This is where mocking pays off most. Anything you don't control belongs behind a stub by default.

### Payment providers

Stripe, Braintree, and Adyen have their own sandboxes, but tests still hit the network. Mock the iframe or the API call and return a deterministic success.

```ts
await page.route('**/v1/payment_intents', route =>
  route.fulfill({
    json: { id: 'pi_test', status: 'succeeded', client_secret: 'cs_test_xxx' },
  })
);
```

For Stripe Elements specifically, run their test mode and let real requests through *only* when you're testing the integration itself.

### Email verification

Don't poll a real inbox. Mock the email send and read the link from the request. The page shows nothing for a sent email, so this is one of the few places where asserting on the request itself is right.

```ts
let sentEmail: { to: string; subject: string; link: string } | null = null;

await page.route('**/api/email/send', route => {
  sentEmail = route.request().postDataJSON();
  return route.fulfill({ status: 200, json: { ok: true } });
});

// later, after the page has shown its "check your inbox" message
expect(sentEmail).toMatchObject({ to: 'user@test.dev', subject: expect.stringMatching(/verify/i) });
await page.goto(sentEmail!.link);
```

### Third-party SDKs (analytics, error tracking, feature flags)

Block them outright if your test doesn't depend on them. They add noise and occasional flakiness.

```ts
await page.route(/segment\.io|datadog|sentry/, route => route.abort());
```

## Setting Routes for the Whole Suite

For routes that should apply to every test, set them in a fixture or in `playwright.config.ts` via `use.extraHTTPHeaders` and route handlers configured per project.

The clean place is an auto-fixture (see `playwright-fixtures`):

```ts
mockThirdParties: [
  async ({ context }, use) => {
    await context.route(/segment\.io|datadog|sentry/, route => route.abort());
    await use();
  },
  { auto: true },
],
```

Note `context.route()` rather than `page.route()`: it applies to every page in every context this fixture touches.

Put the happy-path answers in the fixture and let a test add its own error or variant with `page.route()`. A page route always answers before a context route, and within one level the route registered last answers first. So the test's route wins and the fixture's stays the default for everything else.

## Fail on Requests Nobody Described

A request with no route goes to the real network, and the test passes until that server is slow or down. For each host you mock, register a catch-all first that records and aborts, then the specific routes after it. They are registered later, so they answer first; anything else for that host lands in the catch-all.

Put the catch-all in the fixture, on the context. A catch-all registered with `page.route()` would answer before every context route, including the fixture's happy path.

```ts
mockRates: [
  async ({ context }, use) => {
    const unhandled: string[] = [];

    await context.route('**/api.thirdparty.com/**', route => {
      unhandled.push(route.request().url());
      return route.abort('blockedbyclient');
    });
    await context.route('**/api.thirdparty.com/v1/rates', route => route.fulfill({ json: rates }));

    await use();
    expect(unhandled).toEqual([]);   // fails the test that made the call
  },
  { auto: true },
],
```

This covers one host. For a whole journey, HAR replay with `notFound: 'abort'` (below) is the strict version.

## Assert the Outcome, Not the Request

Write a route from the server's side: when this request arrives, answer as the server would. To check that the app sends the right body or header, make the route reject a bad one (a 400, a 401, the 409 in Conditional Routing above) and assert what the user sees. A test that reads `postDataJSON()` and asserts on it checks how the app is written, and still passes when the page ignores the answer.

Assert on the request only for one-way calls with no visible result, such as analytics or the email send above.

If the repository also mocks with MSW for component tests or stories, share the payload builders between the MSW handlers and these routes, so both describe the same server.

## HAR Record and Replay

For tests that interact with a complex API surface, recording a real session as a HAR file and replaying it gives you fidelity without coupling to live data.

### Record once

```ts
test('record HAR', async ({ page }) => {
  await page.routeFromHAR('e2e/har/dashboard.har', {
    update: true,                              // record mode
    notFound: 'fallback',                      // unmatched requests go to network
  });
  await page.goto('/dashboard');
  // perform the journey you want to capture
});
```

Run once with `update: true` to capture; commit the resulting HAR.

### Replay on every test

```ts
test('dashboard loads from HAR', async ({ page }) => {
  await page.routeFromHAR('e2e/har/dashboard.har', { notFound: 'abort' });
  await page.goto('/dashboard');
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
});
```

`notFound: 'abort'` is strict: any request not in the HAR fails. This catches unexpected new calls during development.

HARs are best for read-only journeys (dashboards, reports, browse pages). Write flows are better hand-mocked because the request body matters.

## When Not to Mock

Mocking is a tool to apply selectively. The cases where you should *not* mock:

- **The thing you're testing.** Tests of the checkout API hit the real checkout API. Tests of the search results hit the real search service.
- **End-to-end smoke suites.** A small number of tests should hit the real backend stack to verify integration. Tag them `@integration` and run them separately if they're slow.
- **When the mock would be more code than the integration.** A simple GET-and-render page doesn't need a mock; the real backend is faster than maintaining stubs.

The bulk of your suite (UI behaviour, component states, error rendering, edge cases) wins from mocking. The minority that genuinely tests integration shouldn't.

## Determinism: Time, Random, IDs

Mocking the network gets you most of the way to deterministic tests. The other sources of nondeterminism:

- **Time.** Use `page.clock.install()` to freeze and advance time deterministically when the installed Playwright version supports the Clock API; verify with `npx playwright --version` before encoding this in a shared helper.
  ```ts
  await page.clock.install({ time: new Date('2025-01-01T00:00:00Z') });
  await page.clock.fastForward('30:00');   // advance 30 minutes
  ```
- **Random IDs.** Mock the response so the IDs are stable, or stub `crypto.randomUUID` via `addInitScript`.
- **Animations.** Disable in screenshots (`animations: 'disabled'`) and rely on auto-waiting for behaviour.

## Anti-Patterns

| Anti-pattern | Why it's wrong | Fix |
|---|---|---|
| Letting real third-party calls through everywhere | Tests flake when the third party flakes | Mock by default; let through where intent demands it |
| Mocking *every* call, including your own backend | Tests stop catching backend regressions | Real backend by default for *your* services; mock outside dependencies |
| HAR captured against staging, replayed against production | Subtle drift between captured and live responses | Re-record when the API changes |
| Inline mock setup at the top of every test | Repeated noise | Auto-fixture for cross-cutting mocks; per-test for case-specific |
| Mocking after `page.goto()` | The first request already fired | Set routes before navigation |
| Asserting on an intercepted request when the page shows the outcome | Tests how the app is written; passes even if the page ignores the response | Make the route reject a bad request as the server would and assert what the user sees |
| No catch-all for a mocked third party | An unmocked call reaches the real network and the test depends on it | Register a record-and-abort catch-all first, on the context in the fixture; assert it stayed empty |
| Stringifying JSON manually | Easy to forget content-type, easy to typo | Use the `json:` shortcut |
| Mocking response shape that diverges from production | Tests pass on a fictional API | Generate mock fixtures from real responses; review when API changes |
| One shared fixture is the only evidence of a contract, reused by every tier | Shared fixtures stop drift *between* tiers, but can leave every tier agreeing on the same wrong protocol, with nothing failing when the real upstream changes | Keep one independent check against the real boundary (a tagged live smoke test, a provider-verified contract test, or a periodic re-record with review) sized to the risk |
| `await page.waitForResponse(...)` *and* mocking the same call | Confusing: the waited response is the mock | Either mock or wait, not both |

## Cross-References

- The web-first assertions you use after the network is stable: `playwright-assertions`.
- Auth flows often need third-party mocking: `playwright-auth`.
- Network-driven flake diagnosis: `playwright-reliability`.
- Setting routes via fixtures cleanly: `playwright-fixtures`.

## Validation

- Run `npx playwright test` on the focused spec. Expect a pass with the third party unreachable.
- Routes are registered before navigation.
