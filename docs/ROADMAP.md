# Torn MCP - Roadmap

Current version: **v0.12.11**. Roadmap reflects actual repo state - no drift.

| Phase                                   | Focus                                             | Effort   | Status     |
| --------------------------------------- | ------------------------------------------------- | -------- | ---------- |
| **1 - Core server & tools**             | MCP server, grouped tools, auth, rate limiting    | dev time | ✅ shipped |
| **2 - Intelligence & data correctness** | Aggregation tools, complete data, validation      | dev time | ✅ shipped |
| **3 - Lean runtime**                    | Drop heavy framework, native transport            | dev time | ✅ shipped |
| **4 - Observability & ops**             | Version reporting, weekly sync, CI, protection    | dev time | ✅ shipped |
| **5 - Schema metadata**                 | Key-level + stability badges                      | dev time | ✅ shipped |
| **6 - Response schemas**                | Type the intelligence layer; expose return shapes | ~8-12h   | ✅ shipped |
| **7 - Contract tests**                  | Prove tools match the spec                        | ~4-6h    | ✅ shipped |
| **8 - Live conformance**                | Validate real Torn responses against the schema   | ~6-10h   | ✅ shipped |
| **9 - Additive enrichment**             | Keep canonical data; add views beside it          | dev time | ✅ shipped |
| **10 - Canonical output channel**       | Schema-true `structuredContent` + human text      | ~6-10h   | ✅ shipped |

## 🐞 Bug Fixes

Tracks shipped fixes and open bugs. New bugs land as ⏳ Proposed; flip to ✅ with the ship version when fixed.

| Bug                                                                        | Status   | Version | Notes                                                                                                            |
| -------------------------------------------------------------------------- | -------- | ------- | ---------------------------------------------------------------------------------------------------------------- |
| Discovery return-shape wrong for drifted endpoints                         | ✅ Fixed | v0.9.3  | Live-verified overrides correct auctionhouselisting, raidreport, territorywarreport, enlistedcars                |
| Conformance seeds broke on three endpoints                                 | ✅ Fixed | v0.9.4  | racing/race seeds a finished race; attacklog + eliminationteam documented as expected skips                      |
| Four endpoints wrongly marked un-seedable                                  | ✅ Fixed | v0.9.5  | crimes/subcrimes use crime-type ids, itemdetails seeds a UID, attacklog injects a log code                       |
| Id-scoped endpoints unclear vs list siblings                               | ✅ Fixed | v0.9.6  | Tool descriptions name the path param (e.g. `trade (requires tradeId)`) instead of generic id                    |
| Workflows missing least-privilege permissions                              | ✅ Fixed | v0.9.7  | Add `contents: read` to all three workflows; resolves 4 CodeQL alerts                                            |
| Dev-tooling dependency vulnerabilities (ws, js-yaml)                       | ✅ Fixed | v0.9.8  | Pin patched transitive versions via package.json overrides; npm audit clean                                      |
| Deprecated Node-20 workflow actions                                        | ✅ Fixed | v0.9.9  | Bump checkout/setup-node to v6, upload-artifact to v7 (Node 24 runtime)                                          |
| `analyze_player` personalstats always null                                 | ✅ Fixed | v0.11.0 | Torn needs `cat`; now sent as `all`, and a failure is reported in `personalstats_error` instead of a silent null |
| `/property/{id}/property` missing from `torn_property`                     | ✅ Fixed | v0.11.0 | Catalog kept dropping parameterized paths whose last segment equals the tag                                      |
| API key accepted via `?key=` (could land in Cloudflare invocation logs)    | ✅ Fixed | v0.11.0 | Header only; query string not forwarded; invocation logs disabled in wrangler.toml                               |
| Item-name resolver broke numeric id lists and uid endpoints                | ✅ Fixed | v0.11.0 | `206,207` passes through; `itemdetails`/`itemstats` never name-resolve; mixed lists rejected                     |
| Sessions broke after a Durable Object restart (400 instead of 404)         | ✅ Fixed | v0.11.0 | Fresh DO answers 404 "Session not found" so clients re-initialize; verified with a forced `wrangler dev` restart |
| Merged id/no-id variants lost the id variant's params                      | ✅ Fixed | v0.11.0 | Catalog keeps `idQuery`/`idSummary`; validation targets the called variant and rejects unknown params            |
| Tool descriptions too long for clients (torn 19.7k chars)                  | ✅ Fixed | v0.11.0 | Long enums elided (+N more), return keys moved to discovery, ≤5000 chars enforced by a registration test         |
| Compile-only conformance marked baseline bugs "resolved"                   | ✅ Fixed | v0.11.0 | Resolution needs runtime evidence; otherwise "baseline not evaluated"                                            |
| Baseline refresh committed a catalog from an uncommitted spec              | ✅ Fixed | v0.11.0 | Refresh commits spec + all generated artifacts together; contract test checks the manifest specHash              |
| README counts / advisories stale                                           | ✅ Fixed | v0.11.0 | Tool table generated from the catalog and checked by the contract test                                           |
| CSV snapshot endpoints failed as "non-JSON"                                | ✅ Fixed | v0.11.0 | `[csv]` badge; raw CSV returned; Torn's 200-with-error envelope documented                                       |
| Auto-derived discovery override contradicted the schema (user/competition) | ✅ Fixed | v0.11.0 | Overrides only for container-type mismatches on spec-defined keys; unions and foreign key sets never override    |
| Idle clients kept session Durable Objects awake (free-tier duration cap hit) | ✅ Fixed | v0.11.1 | Worker answers `GET /mcp` with 405 + `Allow: POST, DELETE` instead of opening a standalone SSE stream per session |
| claude.ai custom connectors could not send the key (custom header name `X-Torn-Api-Key` rejected at save) | ✅ Fixed | v0.11.2 | Worker also accepts the pre-approved `x-api-key` header and `Authorization: Bearer <key>`; README documents the connector setup |
| Connector directory review: tools had no annotations; `torn_user` description cut at ~4000 chars | ✅ Fixed | v0.11.3 | Every tool declares a title + `readOnlyHint`/`destructiveHint: false`/`idempotentHint`/`openWorldHint`; grouped descriptions ≤4000 chars (shared enums and key levels in a legend) |
| Directory policy: tool descriptions must not name other tools | ✅ Fixed | v0.11.4 | Grouped tool legends no longer point to `torn_list_endpoints`; a test fails if any description names another tool |
| Connector directory: clients without custom headers had no way to send a key | ✅ Fixed | v0.12.0 | OAuth 2.1 (DCR + PKCE) sign-in page where the user pastes their Torn key; key stored only encrypted under the token; keyless `/mcp` now answers 401 with OAuth metadata |
| Item market tools saw only the last page of listings (wrong lowest price) | ✅ Fixed | v0.12.4 | Page merge now concatenates lists nested inside objects (`itemmarket.listings`) |
| Hand-made OAuth `client_id` skipped the redirect rules (`http://` hosts accepted, bad URL gave 500) | ✅ Fixed | v0.12.5 | `decodeClientId` re-applies the registration checks, so `/authorize` answers 400 |
| Torn error 17 (backend error) never retried: it comes as HTTP 200 | ✅ Fixed | v0.12.5 | Retried like HTTP 5xx; error 5 (too many requests) is not retried, it would only spend more of the minute budget |
| Torn errors gave no fix hint | ✅ Fixed | v0.12.5 | Codes 2, 5, 8, 9, 13, 14, 16, 18 add what to do (e.g. 16: make a Limited or Full key) |
| A hung Torn call held the session with no timeout | ✅ Fixed | v0.12.5 | 10 s per attempt, then retried; the final error says Torn did not answer |
| Page cap hit silently; early stops always blamed "subrequest limit" | ✅ Fixed | v0.12.5 | `_pages_partial` names the real reason (page cap or the Torn error) |
| Empty time window re-fetch walked up to 40 more pages | ✅ Fixed | v0.12.5 | The "most recent instead" fallback fetches one page |
| `ids` / `item_ids` lists had no maximum | ✅ Fixed | v0.12.5 | At most 10 ids per call (`MAX_IDS`) |
| Summary tools hid failed sub-calls (`.catch(() => null)`) | ✅ Fixed | v0.12.5 | `members_error`, `employees_error`, `*_territory_error`, `market_value_error`, `reference_value_error` |
| Calls not identifiable in the player's Torn API log | ✅ Fixed | v0.12.5 | Every call sends Torn's `comment=torn-mcp` |
| `index.ts` fetch path had no tests | ✅ Fixed | v0.12.5 | `src/index.test.ts` runs the Durable Object in Node via a `cloudflare:workers` stub |
| Open Dependabot bumps (#44, #46, #47, #49, #50) | ✅ Fixed | v0.12.5 | fast-uri 3.1.9, qs 6.17.1, undici 7.30.1 + wrangler 4.156.0, @hono/node-server 2.1.8, hono 4.13.18 folded into one lockfile change |
| Conformance went green with a broken or expired test key (every call skipped) | ✅ Fixed | v0.12.6 | `/user/basic` is checked first; a rejected key fails the run and no other endpoint is called |
| Conformance went green in silent compile-only mode when the secret was missing | ✅ Fixed | v0.12.6 | CI sets `CONFORMANCE_REQUIRE_KEY=1`; a missing key fails the run (explicit `--compile` still allowed) |
| A run that skipped most endpoints, or many unexpected ones, still passed | ✅ Fixed | v0.12.6 | Fails above 50% skipped or more than 5 unexpected skips (`TORN_CONFORMANCE_MAX_UNEXPECTED_SKIPS`); each unexpected skip is a run-page warning |
| `--update-baseline` could write an empty baseline (compile-only run or broken key) | ✅ Fixed | v0.12.6 | Refuses to snapshot a run that tested too little; derived overrides are not rewritten after a key failure |
| Admin `GH_PAT` persisted in `.git/config` on every conformance and sync run | ✅ Fixed | v0.12.6 | `persist-credentials: false`; the PAT is only in the env of the final push step |
| Conformance had no timeouts and no concurrency guard | ✅ Fixed | v0.12.6 | 15 s per Torn call, 30 min job cap (20 min for sync), one run at a time per workflow |
| Conformance skip notes were cryptic for HTTP errors and non-JSON bodies | ✅ Fixed | v0.12.6 | `lib/conformance-http.mjs` reports `HTTP 502`, `non-JSON response`, timeouts; keys scrubbed from errors; calls carry `comment=torn-mcp-conformance` |
| `zod` < 4.6.6 (high, memory exhaustion on large constrained collections) | ✅ Fixed | v0.12.6 | Upgraded to zod 4.6.7; `z.record` now names its key type |
| `body-parser` 2.3.0 (high) and `ip-address` 10.7.2 (moderate), via the MCP SDK | ✅ Fixed | v0.12.6 | Lockfile bump to 2.4.0 and 10.7.6 |
| CodeQL `js/prototype-pollution-utility`: page merge copied `__proto__` / `constructor` / `prototype` keys, so a crafted payload could change `Object.prototype` | ✅ Fixed | v0.12.7, v0.12.8 | `mergePages` and `mergeObject` skip those keys (v0.12.8: plain `===` checks so CodeQL sees the guard); tests prove `({}).polluted` stays undefined |
| Weekly conformance failed every run since v0.12.6: the key check read `basic.id`, but `/user/basic` returns the user under `profile` | ✅ Fixed | v0.12.9 | `userIdFromBasic` reads `profile.id`; gate test uses the real response shape |
| Weekly OpenAPI sync failed since OpenAPI 6.20: `torn_user` description went over 4000 chars, and inventory `cat` became required | ✅ Fixed | v0.12.9 | Tag descriptions shorten summaries and enum lists step by step until they fit; 8 new endpoints from OpenAPI 6.23.1 synced |
| Torn API errors came as HTTP 200; Torn now sends real 4xx/5xx when asked (default from 1 Jun 2027) | ✅ Fixed | v0.12.10 | Every Torn call sends `X-Http-Status-Codes: true`; retry reads the Torn error code first, so error 5 as HTTP 429 is not retried |
| Conformance skipped 5 endpoints it could test (ochistory, itemhistory, itemstats, property, elimination) | ✅ Fixed | v0.12.11 | Seeds for the 4 id endpoints; off-season `torn/elimination` documented; `torn/itemstats` live envelope is `itemstats`, not the spec's `itemdetails` (baseline + discovery override) |
| `picomatch` <= 4.0.7 (high, dev only via vitest) | ⏳ Proposed | - | No patched release exists yet; bump when one ships |

## ✨ Features

Tracks shipped features and future ideas. Ideas land as ⏳ Proposed; flip to ✅ with the ship version when done.

| Feature                                      | Status     | Version | Notes                                                                                                                           |
| -------------------------------------------- | ---------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Reality-derived response shapes in discovery | ✅ Shipped | v0.10.0 | Conformance auto-derives structural-drift shapes into discovery; manual overrides stay the curated authority for nested renames |
| OAuth token revocation (RFC 7009) | ✅ Shipped | v0.12.5 | `/revoke` deletes the token record (needs the token's secret half); a revoked refresh token also ends its access token |
| Multi-selection batching (`/user?selections=a,b`) | ✅ Shipped | v0.12.5 | `torn_selections`: up to 10 selections of one tag in one Torn call; names checked against the catalog first |
| Deprecated-endpoint badge + OpenAPI 6.24.1 | ✅ Shipped | v0.12.10 | Endpoints Torn marks deprecated (`faction/warfare`, removed 1 Jan 2027) show `⚠ deprecated` in tool descriptions; adds `forum/search` |

## ✅ Phase 1 - Core server & tools

| Task                                          | Effort   | Version | Notes                                                            |
| --------------------------------------------- | -------- | ------- | ---------------------------------------------------------------- |
| ✅ Remote MCP server on Cloudflare Workers    | dev time | v0.1.0  | Connect any MCP client to live Torn data with just an API key.   |
| ✅ Nine grouped tools covering every endpoint | dev time | v0.1.0  | One tool per Torn category; reaches all data endpoints.          |
| ✅ Per-request API key from header            | dev time | v0.1.0  | The key is never stored or logged; each request carries its own. |
| ✅ Per-key rate limiting                      | dev time | v0.1.0  | Stays within Torn's 100-calls-per-minute limit automatically.    |

**Ships on:** v0.1.0

## ✅ Phase 2 - Intelligence & data correctness

| Task                                  | Effort   | Version | Notes                                                               |
| ------------------------------------- | -------- | ------- | ------------------------------------------------------------------- |
| ✅ Twelve intelligence tools          | dev time | v0.1.0  | Ready-made summaries: player analysis, war readiness, market deals. |
| ✅ Complete paginated data            | dev time | v0.1.0  | Follows result pages and returns everything, never a silent cut.    |
| ✅ Human-readable timestamps          | dev time | v0.2.0  | Shows Torn City Time instead of raw epoch numbers.                  |
| ✅ Parameter validation with guidance | dev time | v0.2.0  | Tells the model the allowed values instead of a vague error.        |
| ✅ Item name lookup                   | dev time | v0.4.0  | Accepts an item name like "Xanax" and finds its id for you.         |
| ✅ Optional filters surfaced          | dev time | v0.4.0  | Shows category filters so results come back useful, not empty.      |

**Ships on:** v0.1.0 - v0.4.0

## ✅ Phase 3 - Lean runtime

| Task                               | Effort   | Version | Notes                                                       |
| ---------------------------------- | -------- | ------- | ----------------------------------------------------------- |
| ✅ Drop heavy framework dependency | dev time | v0.3.0  | Lighter, faster server with zero known security advisories. |

**Ships on:** v0.3.0

## ✅ Phase 4 - Observability & ops

| Task                                   | Effort   | Version | Notes                                                          |
| -------------------------------------- | -------- | ------- | -------------------------------------------------------------- |
| ✅ Version + health endpoints          | dev time | v0.2.0  | Anyone can check which Torn API version the server runs.       |
| ✅ Weekly spec sync with change report | dev time | v0.2.0  | Auto-detects Torn API changes and reports exactly what moved.  |
| ✅ CI checks on every change           | dev time | v0.2.0  | Type and test checks run before anything ships.                |
| ✅ Protected main branch               | external | v0.2.0  | Guards the published code from accidental or unwanted changes. |

**Ships on:** v0.2.0

## ✅ Phase 5 - Schema metadata

| Task                            | Effort   | Version | Notes                                                         |
| ------------------------------- | -------- | ------- | ------------------------------------------------------------- |
| ✅ Key-level + stability badges | dev time | v0.5.0  | Flags which key an endpoint needs and warns on unstable ones. |

**Ships on:** v0.5.0

## ✅ Phase 6 - Response schemas

| Task                                                | Effort   | Version | Notes                                                                                    |
| --------------------------------------------------- | -------- | ------- | ---------------------------------------------------------------------------------------- |
| ✅ Type the intelligence tools from response shapes | dev time | v0.6.0  | Catch Torn field renames automatically instead of letting summaries quietly go blank.    |
| ✅ Tell the model what each tool returns            | ~3-4h    | v0.9.0  | Discovery lists each endpoint's response fields; tool descriptions show the return keys. |

**Ships on:** v0.6.0 - v0.9.0
**Unlocks:** model knows the result shape before calling

## ✅ Phase 7 - Contract tests

| Task                        | Effort   | Version | Notes                                                                  |
| --------------------------- | -------- | ------- | ---------------------------------------------------------------------- |
| ✅ Spec contract test suite | dev time | v0.6.1  | Prove every tool calls Torn correctly and stays in sync with the spec. |

**Ships on:** v0.6.1

## ✅ Phase 8 - Live conformance harness

| Task                                     | Effort   | Version | Notes                                                                                       |
| ---------------------------------------- | -------- | ------- | ------------------------------------------------------------------------------------------- |
| ✅ Conformance harness + weekly workflow | dev time | v0.6.2  | Calls every endpoint weekly and checks the real response matches the schema.                |
| ✅ First live run + triage tuning        | dev time | v0.8.1  | Ran the full sweep; sorts real drift from spec quirks and input gaps.                       |
| ✅ Plain-English report                  | dev time | v0.8.2  | Says which field is wrong and why, grouped so a human can scan it.                          |
| ✅ Known-drift baseline                  | dev time | v0.8.3  | Records Torn's standing bugs so the run fails only on new drift, not existing.              |
| ✅ One-click baseline refresh            | ~1h      | v0.9.1  | Manual workflow re-snapshots accepted drift and commits it, with a diff in the run summary. |
| ✅ Documented-skip triage                | ~1h      | v0.9.2  | Splits expected un-seedable skips from unexpected ones; flags any that become testable.     |
| ✅ Upstream spec-issue report            | dev time | v0.9.2  | Wrote up the 18 baselined Torn spec bugs for reporting back to Torn.                        |

**Ships on:** v0.6.2 - v0.9.2
**Found:** ~18 spots where Torn's live data diverges from its own docs (baselined)

## ✅ Phase 9 - Additive enrichment

| Task                               | Effort   | Version | Notes                                                                         |
| ---------------------------------- | -------- | ------- | ----------------------------------------------------------------------------- |
| ✅ Make enrichment non-destructive | dev time | v0.7.0  | Keep the raw value the schema defines and add the readable version beside it. |

**Ships on:** v0.7.0
**Unlocks:** tool output stays close to the validated schema

## ✅ Phase 10 - Canonical output channel

| Task                                           | Effort   | Version | Notes                                                                     |
| ---------------------------------------------- | -------- | ------- | ------------------------------------------------------------------------- |
| ✅ Emit schema-true data as structured content | dev time | v0.8.0  | The raw data goes in its own channel, kept close to the schema.           |
| ✅ Keep the human/summary view as text         | dev time | v0.8.0  | Presentation sits beside the contract so consumers pick raw or formatted. |

**Ships on:** v0.8.0
**Unlocks:** tool output validated against the schema; consumers choose raw vs formatted
