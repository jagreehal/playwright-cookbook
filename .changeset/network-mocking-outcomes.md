---
"playwright-cookbook": patch
---

The `playwright-network-mocking` skill adds two sections: fail on requests nobody described (a record-and-abort catch-all registered first on the context, since page routes answer before context routes) and assert the outcome, not the request (make the route reject a bad request as the server would). It also says to keep happy-path routes in a fixture and add per-test overrides, and to share payload builders with MSW handlers where a repo has both.
