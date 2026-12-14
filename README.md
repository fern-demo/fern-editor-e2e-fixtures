# fern-editor-e2e-fixtures

Shared docs-site fixtures for **Fern Editor e2e tests** (`playwright/dashboard/editor-*.spec.ts` in
`sdk-gen-fern-platform`). One page per test case — add a page here rather than standing up a new site.

This is test scaffolding, not a customer or demo site. Do not treat any page as real content.

## Pages

| Slug | File | Covers |
|---|---|---|
| `unknown-mdx` | `fern/pages/unknown-mdx.mdx` | FERN-307 UC-01..04 — an unknown tag renders as a locked source block, edits elsewhere don't touch it, typing into it is a no-op |
| `runnable-endpoint` | `fern/pages/runnable-endpoint.mdx` | FERN-307 UC-05 — a `RunnableEndpoint` page opens with no "Unsupported markdown tag" message |
| `faq-snippet` | `fern/pages/faq-snippet.mdx` | FERN-307 FS-01 — a Help Center FAQ snippet link stays a link when other text is edited (ElevenLabs, Pylon #22382) |
| `hidden-page` | `fern/pages/hidden-page.mdx` | FERN-307 FS-04/05 — a `hidden: true` page opens with no "Something went wrong" and stays hidden after save (Transak, Pylon #20344) |
| `long-page` | `fern/pages/long-page.mdx` | FERN-308 LP-03/04/06 — typing latency, time-to-first-edit, and Chrome scroll stability on a long page |
| `xss-payload` | `fern/pages/xss-payload.mdx` | FERN-310 XS-01 — script / event-handler payloads stay inert in the editor |

Add future editor fixtures as new pages here. Keep each page minimal and self-contained so one fixture
can't break publish for the whole site.

## Orgs / environments

This one repo is connected to a dashboard org in each environment the editor e2e runs against:

| Environment | Dashboard org | `fern.config.json` organization | Publish with |
|---|---|---|---|
| prod (default `DASHBOARD_URL`) | `fern-editor-smoke-test-prod` | `fern-editor-smoke-test-prod` (committed) | stable `fern` CLI (`fern generate --docs`) |
| beta / staging | `fern-editor-smoke-test-beta` | swap to `fern-editor-smoke-test-beta` | **`fern beta`** command (targets the beta/dev backend) |

Because `fern.config.json` holds a single `organization`, publishing the same content to the beta org
needs that value swapped (or an environment-specific config/branch). The committed default is prod.
**Beta must be generated via the `fern beta` command**, not the stable `fern` CLI.

## How the e2e specs use it

Each spec points at this site + a page slug via env (mirrors `editor-site-shapes.spec.ts`). The docs
URL differs per environment:

```
# prod
EDITOR_FIXTURES_DOCS_URL=fern-editor-smoke-test-prod.docs.buildwithfern.com
# beta
# EDITOR_FIXTURES_DOCS_URL=<beta docs url for fern-editor-smoke-test-beta>
EDITOR_UNKNOWN_TAG_PAGE_SLUG=unknown-mdx
EDITOR_RUNNABLE_ENDPOINT_PAGE_SLUG=runnable-endpoint
```

## Remaining setup (needs dashboard access — not done by the scaffold)

1. Install the **Fern GitHub App** on this repo and connect it to **`fern-editor-smoke-test-prod`** (prod)
   and **`fern-editor-smoke-test-beta`** (beta) in the respective dashboards, so the editor can open/commit.
2. Publish the docs site in each environment and confirm the real instance URLs (update `fern/docs.yml`):
   prod via the stable `fern` CLI; **beta via `fern beta`** (with `organization` set to the beta org).
3. `runnable-endpoint.mdx` references an endpoint — add the backing OpenAPI/`api` config (or adjust the
   `endpoint` attr) so `fern check` and the api-reference resolve.
4. Set the `EDITOR_*` env above as CI vars for the `e2e.yml` workflow (per environment), then drop
   `test.fixme` from `editor-unsupported-content.spec.ts`.
