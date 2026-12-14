# fern-editor-e2e-fixtures

Shared docs-site fixtures for **Fern Editor e2e tests** (`playwright/dashboard/editor-*.spec.ts` in
`sdk-gen-fern-platform`). One page per test case — add a page here rather than standing up a new site.

This is test scaffolding, not a customer or demo site. Do not treat any page as real content.

## Pages

| Slug | File | Covers |
|---|---|---|
| `unknown-mdx` | `fern/pages/unknown-mdx.mdx` | FERN-307 UC-01..04 — an unknown tag renders as a locked source block, edits elsewhere don't touch it, typing into it is a no-op |
| `runnable-endpoint` | `fern/pages/runnable-endpoint.mdx` | FERN-307 UC-05 — a `RunnableEndpoint` page opens with no "Unsupported markdown tag" message |

Add future editor fixtures (hidden page, FAQ snippet, long page, XSS payload, …) as new pages here.
Keep each page minimal and self-contained so one fixture can't break publish for the whole site.

## How the e2e specs use it

Each spec points at this site + a page slug via env (mirrors `editor-site-shapes.spec.ts`):

```
EDITOR_FIXTURES_DOCS_URL=editor-e2e.docs.buildwithfern.com
EDITOR_UNKNOWN_TAG_PAGE_SLUG=unknown-mdx
EDITOR_RUNNABLE_ENDPOINT_PAGE_SLUG=runnable-endpoint
```

## Remaining setup (needs dashboard access — not done by the scaffold)

1. Set `fern/fern.config.json` `organization` to the Fern org this publishes under.
2. Install the **Fern GitHub App** on this repo and connect it to the **e2e test org** (`sso-test-org`)
   in the dashboard, so the editor can open and commit here.
3. Publish the docs site and confirm the instance URL in `fern/docs.yml`.
4. `runnable-endpoint.mdx` references an endpoint — add the backing OpenAPI/`api` config (or adjust the
   `endpoint` attr) so `fern check` and the api-reference resolve.
5. Set the `EDITOR_*` env above as CI vars for the `e2e.yml` workflow, then drop `test.fixme` from
   `editor-unsupported-content.spec.ts`.
