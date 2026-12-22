# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

One directory per AWS Lambda function, each a self-contained deployment bundle. There is no shared package and no build system — a directory is the unit of deploy.

- `defa-luci/` — polls the collections listed in `COLLECTIONS` on `defalucy.com` (Shopify) and pushes in-stock dolls to Telegram.
- `telegram-mcp/` — stateless MCP server behind a Lambda Function URL, exposing one `send_notification` tool that relays a message to Telegram.
- `mdl-mcp/` — stateless MCP server behind a Lambda Function URL, exposing the MDL doll catalogue admin API (`medoley.ru`) as tools: search, dolls, brands, photos, translations and glossary.
- `tests/` — pytest suite covering the pure logic of every function plus the repository conventions below. It is never deployed: the deploy workflow only picks up directories holding a `lambda_function.py`.
- `REVIEW.md` — the review checklist the PR-review workflow follows, including the English-only rule above.

A function directory contains `lambda_function.py` (with the `lambda_handler` entrypoint AWS expects), an optional `requirements.txt`, and a `deploy.json`. **There are no Lambda layers in this account** — every dependency has to end up inside the zip, and the deploy workflow puts it there by running `pip install --target` into the build directory. Adding a dependency means adding a pinned line to that function's `requirements.txt`; nothing is vendored into git.

Runtime must be Python 3.10+ — the code uses `str | None` and builtin generics. Every function runs `python3.13` on `x86_64`.

The build Python must match the Lambda runtime. `pip` resolves interpreter-specific wheels — `charset_normalizer`, pulled in by `requests`, ships a `cp313` binary wheel — so building on a different Python produces a bundle that fails at import time with `Runtime.ImportModuleError`. Both workflows therefore read `runtime` and `architecture` out of each function's `deploy.json` and feed them to `actions/setup-python` and `pip`; nothing is hardcoded. An `arm64` function is built with explicit `--platform manylinux2014_aarch64 --only-binary=:all:` because the runner is `x86_64`.

## Checks

`.github/workflows/ci.yml` runs on every pull request and needs no AWS credentials:

- `ruff check .` — config in `pyproject.toml`, line length 100. Formatting is not enforced.
- `pytest` — `tests/`, no network. `tests/conftest.py` loads each `lambda_function.py` under a distinct module name, since the directories are bundles rather than packages.
- One bundle job per function: it builds the zip exactly as the deploy does, then imports `lambda_function` on the function's own Python. This is what closes the documented failure mode below, where a bundle missing a dependency deploys green and dies on cold start.

`tests/test_repo_conventions.py` enforces the rules a new directory has to satisfy — a valid function name, a callable `lambda_handler`, a complete `deploy.json`, a runtime new enough for the syntax, pinned requirements, a request timeout that fits inside the Lambda timeout, and no committed secret. A new Lambda still needs no workflow edits; it does need to satisfy these.

Run the same checks locally with `pip install -r requirements-dev.txt && ruff check . && pytest`.

## Deploy

Deploys are automatic: pushing or merging to `main` triggers `.github/workflows/deploy.yml`.

The workflow diffs the push against its base, deploys only the directories that changed, and runs one matrix job per function with `fail-fast: false`. Each job installs the function's `requirements.txt` into a staging copy, zips it, and uploads.

A function that already exists in AWS gets `update-function-code`. One that does not is created from `deploy.json` (`runtime`, `role`, `handler`, `architecture`, `timeout`, `memory_size`, and `function_url`), and a directory with no `deploy.json` fails the job rather than being skipped quietly. `deploy.json` is build metadata and is stripped from the bundle. Creation is a one-time path: editing `deploy.json` afterwards changes nothing, because the workflow never reconfigures an existing function — adjust it in AWS, or delete and let the next deploy recreate it.

Because of that, `deploy.json` is a record of *intended* state, not a mirror of AWS. `telegram-mcp/deploy.json` says `timeout: 30`; the live function was created with 15 and still has it. Reconcile in the console.

## Review and merge

Pull requests are the working unit — `main` is deployed on merge, so nothing lands on it unreviewed.

- `.github/workflows/ci.yml` — the checks above, on every PR.
- `.github/workflows/claude-review.yml` — reviews each PR against `REVIEW.md`. Edit the checklist there, not the workflow prompt.
- `.github/workflows/claude.yml` — responds to `@claude` in an issue, a PR comment or a review thread, and pushes fixes to the PR branch.

Both Claude workflows need the GitHub App installed and a `CLAUDE_CODE_OAUTH_TOKEN` secret — a subscription token from `claude setup-token`, not a purchased API key. Swap in `anthropic_api_key` if you would rather bill the API. Neither workflow passes `github_token`: GitHub does not run workflows on commits made with the default `GITHUB_TOKEN`, so passing it would mean CI never runs on the fixes Claude pushes. Without the secret the jobs fail; CI and deploy are unaffected.

Every function currently shares the execution role `defa-luci-role-iy4dhc6v`, which only grants CloudWatch Logs. It is named after one function but used by all of them; giving each MCP server its own role would be an improvement. **The directory name must equal the Lambda function name in AWS.** Adding a new function means adding a directory with a `lambda_function.py` in it — the workflow needs no edits. `workflow_dispatch` allows a manual run, optionally scoped to a space-separated list of function names.

AWS auth is OIDC: secret `AWS_ROLE_ARN` plus repository variable `AWS_REGION` (defaults to `eu-north-1`, where the functions live). The IAM role needs `lambda:UpdateFunctionCode`, `lambda:UpdateFunctionConfiguration` and `lambda:GetFunction`. Setup steps are documented in the workflow's header comment — note in particular that GitHub now issues subject claims containing numeric owner and repo ids (`repo:OWNER@ID/REPO@ID:ref:...`); a trust policy written against the old `repo:OWNER/REPO:ref:...` form fails with `AccessDenied`.

### Secrets and environment variables

A function's environment variables come from one GitHub secret named `LAMBDA_ENV_<FUNCTION_NAME>` — uppercased, hyphens replaced by underscores (`defa-luci` → `LAMBDA_ENV_DEFA_LUCI`). Its value is a JSON object of variable names to values, and the workflow writes it with `update-function-configuration`.

The workflow passes exactly one secret per job, addressed by a name the `detect` job computes into the matrix (`secrets[matrix.env_secret]`). Do not reach for `toJSON(secrets)`: dumping every secret into one variable is the canonical exfiltration pattern, and since July 2026 GitHub automatically holds workflow runs it reads as potentially malicious, blocking them on manual approval. That hold applies to public repositories, is on by default, and there is no setting to turn it off.

That call **replaces the whole environment map**, so the secret is the single source of truth: anything set by hand in the AWS console is wiped on the next deploy, and removing a variable means removing it from the JSON. A function with no such secret keeps whatever environment it already has.

`defa-luci` expects `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_IDS` (comma-separated).

## telegram-mcp design

A single Lambda Function URL speaks MCP's Streamable HTTP transport. The 2026-07-28 revision made the protocol core stateless — `initialize`/`initialized` and `Mcp-Session-Id` were retired — which is what makes one request per invocation viable with no session store. `dispatch` still answers `initialize` so clients on 2025-06-18 and 2025-03-26 connect, echoing back whichever version the client asked for when it is supported.

There is no MCP SDK in the bundle: the server implements the JSON-RPC surface it needs (`server/discover`, `initialize`, `ping`, `tools/list`, `tools/call`) directly, which is a few dozen lines against a dependency that assumes a long-lived process.

Hand-rolling means the 2026-07-28 obligations have to be met by hand. Servers **MUST** implement `server/discover` — it is what replaced the handshake, and a modern client calls it first; answering `-32601` there is what makes a connector report the server as unreachable. Every result carries `resultType: "complete"`, list results carry `ttlMs` and `cacheScope`, and results identify the server under `_meta["io.modelcontextprotocol/serverInfo"]`.

`send_notification` takes Markdown. `markdown_to_telegram_html` renders a practical subset into the small tag set Telegram's HTML parse mode accepts (`b`, `i`, `s`, `a`, `code`, `pre`, `blockquote`); headings become bold, bullets become `\u2022`, and horizontal rules become a line of dashes, because Telegram has no tags for them. Code spans and fenced blocks are lifted out before escaping so their contents are never treated as markup, and link targets are parked behind placeholders so emphasis rules cannot corrupt a URL.

Things worth knowing before changing this:

- **Only Telegram can validate the markup.** Every supported construct was checked against the live API rather than against the docs. If the HTML fails to parse, Telegram answers 400 and the send is retried once as plain text: a notification is worth more unformatted than lost.
- **Raw HTML in the message is escaped, not honoured.** `<b>` typed by a caller arrives as literal text, so a message can never inject markup.
- **Two ways to present the token, one secret.** `Authorization: Bearer` is checked first; `?k=<token>` is the fallback for clients that can only be given a URL — the claude.ai connector form takes a URL and OAuth fields, with nowhere to put a header. Prefer the header: a query string reaches access logs and referrers, a header does not. A present-but-wrong header is a failed attempt and does not fall through to the query parameter.
- **Auth fails closed.** An unset `MCP_AUTH_TOKEN` raises rather than defaulting to open, so a misconfigured deploy returns 503 instead of exposing a public endpoint that spams Telegram. The reason goes to CloudWatch, never to the caller — the endpoint is unauthenticated at that point, so it must not describe its own configuration. Keep it that way — the Function URL itself is `AuthType: NONE`, so this check is the only thing guarding it. Tokens are compared with `hmac.compare_digest`.
- **Partial delivery is reported as such.** A failing chat id no longer aborts the loop, so the result distinguishes "delivered to 2, 1 failed" from a total failure. Only a configuration error (missing token or chat ids) short-circuits before any send.
- **Tool failures are results, not protocol errors.** A Telegram outage returns `isError: true` inside a 200 so the model can see and report it; JSON-RPC error codes are reserved for malformed or unknown requests.
- **The bot token must never reach a response.** Same trap as `defa-luci`: `requests` embeds the URL in `HTTPError` messages. Route new error text through `redact()`.
- **A Function URL rewrites `WWW-Authenticate`.** It reaches the client as `x-amzn-Remapped-www-authenticate`, so the 401 carries no usable challenge. Any future OAuth support would need the discovery hint somewhere else, or API Gateway instead of a Function URL.
- **A public Function URL needs two permissions.** Since October 2025 Lambda requires both `lambda:InvokeFunctionUrl` and `lambda:InvokeFunction` (the latter conditioned on `lambda:InvokedViaFunctionUrl`) in the resource policy. With only the first, every request gets a 403 from Lambda itself, before the handler runs, even with `AuthType: NONE`.
- **Batching is rejected.** JSON-RPC batches were removed from MCP in 2025-06-18, so a top-level array gets `-32600`.

Environment: `MCP_AUTH_TOKEN`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_IDS` (comma-separated).

## mdl-mcp design

The same hand-rolled Streamable HTTP surface as `telegram-mcp` (`server/discover`, `initialize`, `ping`, `tools/list`, `tools/call`, one request per invocation), in front of the MDL backend's `/api/v1`. The backend lives in `../mdl/backend`; its routers and `schemas/` are the contract the tools mirror.

The tools cover what the admin portal does except API key management: `search_dolls`, `get_doll`, `get_field_values`, `create_doll`, `update_doll`, `delete_doll`, `sync_doll_search`, `backfill_eyelash_counts`; `add_doll_stage`, `update_doll_stage`, `delete_doll_stage`, `get_calendar`; `list_brands`, `create_brand`, `rename_brand`, `update_brand`, `reorder_brands`, `delete_brand`; `upload_doll_photo`, `set_photo_crop`, `reorder_doll_photos`, `delete_photo`; `get_doll_translation`, `update_doll_translation`, `refresh_doll_translation`; `list_glossary_terms`, `update_glossary_term`. Every tool is a thin mapping onto one route (the upload onto three, a stage tool onto two), and the backend does the validation. Each tool carries MCP annotations, so the four deletes are marked destructive.

Release and buy dates are a doll's `stages` (`DollStageWrite` in `backend/src/schemas/stage.py`). `create_doll` and `update_doll` send them as one list that replaces every stage of the doll, so `[]` clears them and `null` is a 422. The single-stage tools exist so a model never has to resend the list itself: each reads the doll (`GET /dolls/{id}`), changes one entry by its 0-based `position`, strips the read-only `position` key (`DollStageWrite` forbids extra keys) and `PATCH`es the whole list back. Two writers racing on the same doll can lose one change; that is accepted for an admin tool. `update_doll_stage` with `reschedule: true` does what the admin form's "brand moved the date" box does: the current dates go to `previous_*` and `rescheduled_at` is today in UTC. The stage schema states the precision rules in its description but leaves enforcement to the backend. Search summaries include `stages` when a doll has any. `get_calendar` is `GET /calendar`, the public calendar, with the AVIF thumbnail dropped.

Things worth knowing before changing this:

- **The caller's MDL key is the MCP credential.** A client presents a service key `mdl_sk_<8>_<43>` from the portal's `/admin/api-keys` (as `Authorization: Bearer`, or `?k=` for the claude.ai connector), and the Lambda forwards it unchanged as the API's Bearer token. The Lambda holds no secret and needs no `LAMBDA_ENV_MDL_MCP`. Scopes, expiry and revocation are managed in the portal, and a tool the key lacks a scope for gets the API's 403 back as a tool error. Locally the key is only checked for shape (`API_KEY_RE`), so a made-up key of the right shape still reaches the public read routes (`GET /dolls`, `/brands`, `/dolls/field-values`, `/calendar`). That data is public on the API anyway, and every write is authenticated by the backend.
- **The key must never reach a response or a log.** Error text goes through `redact(text, key)`, and the request log never prints headers or the query string.
- **The API is `https://medoley.ru` unless `MDL_BASE_URL` says otherwise.** The site sits behind basic auth while `SITE_ACCESS=private`, but the `/api` ingress does not, so the Lambda reaches the API directly. The Meilisearch proxy `/s/` *is* behind basic auth, which is why search goes through `GET /dolls` (name substring + exact filters) rather than full-text search.
- **Photo upload fetches a caller-supplied URL.** `ensure_public_url` resolves the host and refuses any address that is not global, on every redirect hop, because the Lambda Runtime API listens on `127.0.0.1`. A DNS answer that changes between that check and the fetch is not defended against. The content type is sniffed from the bytes, never taken from headers. The doll is looked up before the presign, because a confirm against a missing doll is refused only after the object is already in storage. Errors from the storage `PUT` are reduced to a status or exception name, since the presigned URL carries a signature.
- **The upload has a time budget.** The doll lookup, presign, storage PUT and confirm get `TIMEOUT_SECONDS = 15` each. The download gets a `DOWNLOAD_DEADLINE_SECONDS = 30` deadline across every redirect hop, checked per chunk, so a server trickling bytes is cut off with a tool error. `UPLOAD_WORST_CASE_SECONDS` adds those up, and `test_the_worst_case_upload_fits_the_lambda_timeout` keeps it under `deploy.json`'s `timeout: 120`. The Function URL's 6 MB payload limit caps `image_base64` at about 4.5 MB of image; `image_url` is good up to the backend's 10 MB.
- **The API allows 100 requests a minute per IP.** All Lambda invocations share a few egress IPs, so a busy client can hit 429. The tool error says so.
- **Search results are summaries by default.** `detail: "full"` returns every field. Media entries are always trimmed to id, position, URLs, derivative status and crop. Storage keys are internal.

## defa-luci design

The function reads the Shopify storefront JSON feed at `/collections/<handle>/products.json` rather than parsing the rendered page, so it does not depend on theme markup. `fetch_collection_products` pages through one collection's feed until it gets a page shorter than `PAGE_LIMIT`.

Which collections are polled is the hardcoded `COLLECTIONS` map at the top of the module: a Shopify handle to the label the Telegram message uses for it (Russian where the collection has no brand name of its own). It currently holds `dolls`, `defa-lucy-collection`, `series-punk-1` and `defa-lucy-play` — the four collections that carry dolls. The store's other two, `fashion-packs` and `bodysuits`, are outfits rather than dolls and are deliberately left out; `test_the_clothing_collections_are_not_polled` pins that. `fetch_collections` walks it in order and fails the whole run if any one collection fails — a partial poll would report the missing half as "nothing in stock", which reads exactly like a real empty result. Adding a handle costs one more request per invocation, so it has to be weighed against `TIMEOUT_SECONDS`; `test_the_worst_case_request_time_fits_the_lambda_timeout` pins that budget.

`extract_available_products` keeps a product when any variant has `available is True`, and reports the cheapest available variant price. Before that it drops anything whose handle is in `EXCLUDED_PRODUCT_HANDLES` — products that sit in a doll collection but are not dolls, such as the bare DIY body `ultraflex-1-0-diy-doll-kit` ("DEFA LUCY PLAY ARTIST KIT") in `defa-lucy-play`. Add a handle there to silence a non-doll product. Every field is read defensively (`isinstance` checks, `.get`) because the feed is third-party and untyped.

`merge_available_products` then folds the per-collection results into one list. Collections overlap — a doll in `series-punk-1` is usually in `dolls` too — so a product is listed once, carrying every collection it was found in under `collections`. Identity comes from `product_key`: the feed's `id` when it is a scalar, the handle when it is not, and otherwise nothing at all, so two products that cannot be identified are never merged into one.

Then, only if something is in stock, `build_telegram_message` renders the list and `send_telegram_messages` posts it to every chat id.

Things worth knowing before changing this:

- **Silent empty results are the expected failure mode.** If the collection handle changes or the store stops exposing `products.json`, the handler returns `available_count: 0` with a 200, not an error. Verify against the live feed rather than trusting a green run.
- **The function has no memory.** Every invocation notifies about everything currently in stock, so it will re-send the same dolls on every schedule tick. Any deduplication would need external state (DynamoDB, S3) that does not exist yet.
- **Never let the bot token reach a response body.** `requests` embeds the full URL in `HTTPError` messages, and the Telegram API URL contains the token. `redact()` exists for exactly this; route any new error text through it.
- **A deploy that drops a dependency fails silently until invocation.** `update-function-code` succeeds regardless; the function then dies on cold start with `Runtime.ImportModuleError`. The CI bundle job and the deploy's own import check now catch this before the upload, but neither runs the handler — after changing the bundle's contents, invoke once and read the log rather than trusting a green workflow run.
- **The message is not chunked.** Telegram rejects messages over 4096 characters, so a large restock currently fails the send and returns a 502.
- **One failing chat id aborts the whole send.** Unlike `telegram-mcp`, which reports partial delivery, `send_telegram_messages` raises on the first failure: chats already messaged are reported as a total failure, and the next run re-sends to them. Pinned by `test_a_failing_chat_currently_aborts_the_whole_send`.

`lambda_handler` maps failures to status codes: `HTTPError` → 502, other `RequestException` → 502, anything else (including missing configuration) → 500. All responses are built by `json_response` and serialized with `ensure_ascii=False`.

Everything written into this repository is in English: code, comments, commit messages, workflow files, documentation and review output. The one exception is user-facing Telegram strings, which stay Russian — keep them that way.
