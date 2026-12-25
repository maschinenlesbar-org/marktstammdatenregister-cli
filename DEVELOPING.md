# Developing `marktstammdatenregister-cli`

Architecture, testing, and the live-API quirks of the Marktstammdatenregister (MaStR)
public search API. Read this before changing the client or CLI.

## What this is

A typed client + CLI for the MaStR public unit-search backend, part of the `*-cli`
family. It follows the shared two-layer blueprint (a dependency-free client,
`packages/client`, usable as a library, and a commander CLI, `apps/cli`, over it) with the
family's two test seams. Where MaStR diverges from the family defaults, this file
documents why — **match this repo, not the generic blueprint.**

## Commands

```bash
npm install
npm run build       # compiles every workspace (tsc -b) to its dist/
npm run typecheck   # tsc -b over every workspace, as build
npm test            # pretest builds, then `node --test` over each workspace's dist/test
npm run coverage    # the same tests in one run, with a coverage report
npm start -- --help # run the CLI from the build (node apps/cli/dist/src/cli/index.js)
npm run bump -- <patch|minor|major>  # bump every published app (apps/cli, apps/mcp), commit, tag vX.Y.Z
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

CI (`ci.yml`) type-checks, builds and tests on Node 22/24/26, then packs each published app
(the CLI and the MCP server), checks the pack left nothing behind, installs it globally with the
registry out of reach and runs its bins; its `interop` job runs the MCP server against the
official MCP client. `images.yml` builds, smoke-tests and scans both container images on every
push and weekly (see [Container image](#container-image)). `release.yml` (on a `v*` tag, made by `npm run bump`) has three jobs. **pack**
(read-only): verify the tag against `apps/cli/package.json`, test, `npm pack --workspace
apps/cli`, record the tarball's and the notes' sha256 as job outputs. **sbom** (read-only):
`npm ci --ignore-scripts`, then the CycloneDX tool from the isolated, lockfile-pinned
`tools/sbom/` (`npm ci --ignore-scripts --prefix tools/sbom`, run from its `node_modules/.bin`,
never `npx`), two SBOMs scoped to the `apps/cli` workspace. **release** (the only job with
`contents: write`): download both artifacts, check them against the pack job's digests, create
the GitHub Release with `gh` (tarball, SBOMs, notes). So no third-party code runs where the
tarball is built or where the write token is. Update the tool by changing its version in
`tools/sbom/package.json` and running `npm install --package-lock-only --ignore-scripts` there;
don't chain its install into an npm script. The conformance test P31
(`apps/cli/test/conformance-p31-release-pipeline.test.ts`) reads the workflow and the lockfile
and checks it. The release also carries both image archives, their SBOMs, `SHA256SUMS` and
signed provenance. `publish.yml` (manual dispatch from the tag) publishes the release's own
files: both tarballs to npm via OIDC Trusted Publishing with provenance, and both images to
ghcr.io, each checked first against the immutable release and the provenance `release.yml`
signed.

## Layout

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/marktstammdatenregister-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/marktstammdatenregister-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/marktstammdatenregister-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers and fixtures (a mock of the register)
apps/mcp/            # @maschinenlesbar.org/marktstammdatenregister-mcp — the MCP server, released with the CLI
packages/log/        # the log records (text/jsonl), shared by both apps
tools/image/         # the container images of both apps (build, push, smoke, SBOM)
tools/interop/       # the built MCP server against the official MCP client (own lockfile)
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag of every published app (npm run bump)
tools/sbom/          # the CycloneDX SBOM tool, own lockfile (release.yml's sbom job only)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so the MCP app shares it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { MastrClient } from
  "@maschinenlesbar.org/marktstammdatenregister-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/marktstammdatenregister-client/internal/engine`)
  for what the CLI needs beyond that; `"./test/*"` reaches the client's test helpers and
  fixtures from the CLI's tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`** (and, the same, in `apps/mcp/package.json`).
  The root has none; a plain `npm version` at the root is refused. Release with
  `npm run bump -- <patch|minor|major>`, which bumps every published app together, commits (the
  bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    types.ts     # MastrUnit + the Kendo envelope + query/filter-column types
    query.ts     # dependency-free query-string builder (sends empty strings!)
    http.ts      # Transport interface + default node:http/https transport
    engine.ts    # URL building, GET, retry/backoff, JSON decode, error mapping
    errors.ts    # MastrError / MastrApiError / MastrNetworkError / MastrValidationError / MastrParseError
    validate.ts  # input rules (Problem functions) + assertValid(), shared by library and CLI
    client.ts    # MastrClient (+ parseMsDate / isoifyDates)
    operations.ts # the skills' use cases: findFilterCodes / countUnits / searchUnits / getUnit
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O (CliDeps / CliIO), the logger and the clock — no env seam (no auth)
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers, global->engine mapping, action()
    output.ts    # JSON render to stdout (+ --iso-dates), terminal controls escaped; an answer
                 # too deep or too large to print is an OutputError naming the cause, with
                 # "try --compact" only where --compact prints it (probed); --compact takes
                 # V8's fast path unless the answer holds a string of 64 Mi characters or more
    commands/units.ts  # the 4 category commands + the `filters` command
    program.ts   # assembles the commander program
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

Two seams make it testable in-process: **`Transport`** (the only HTTP seam) and
**`CliDeps`** (client factory + I/O; `run.ts` returns an exit code).

## How the API works (and where it bites)

MaStR's public search is an **unauthenticated GET** API. Each category is a Kendo UI
Grid endpoint under `/Einheit/EinheitJson/GetErweiterteOeffentlicheEinheit<Cat>`,
returning `{ Data, Total, AggregateResults, Errors }`. All the following were verified
live — the OpenAPI spec is thin, so trust the live behaviour:

| Quirk | Reality | Where handled |
|---|---|---|
| **The Kendo null-request trap** | The endpoint binds a `[DataSourceRequest]`. Omit `group`/`filter` and the whole request binds to null → `{"Errors":"Die Anfrage ist Null."}`. **All five params (`sort`, `page`, `pageSize`, `group`, `filter`) must be present, even empty.** | `client.ts` `units()` always sends the full set; `query.ts` sends empty strings (not dropped) |
| **Logical errors on HTTP 200** | Failures come back as HTTP 200 with a non-null `Errors` — a string, or a Kendo ModelState object (`{"": {"errors": [...]}}`). | `client.ts` throws `MastrApiError` for any non-null `Errors` (messages collected by `describeMastrErrors`) |
| **A second error envelope** | A filter value the register can't read (a dropdown label, a decimal comma, `'5e3'`, an invalid date, `'true'` for a boolean, `null`/`nn` on a non-text column) gets HTTP 200 `{"Error":true,"Message":null,"Type":"danger",…}` — no `Total`, no `Errors`. | `client.ts` `registerRejected()`: a `MastrApiError` (exit 1) that names the usual causes and the `Message` when there is one |
| **Malformed 200 replies** | Only the envelope's top level is checked, never the ~90-field rows' fields: a JSON object, a non-negative integer `Total`, a `Data` array (`null` allowed only with `Total: 0`) of JSON objects (a `null`, number, string or array row is refused, not left to fail whoever reads it) with no more rows than `Total` and than the `pageSize` asked for, and at least one row on a page that `Total` says holds some (`{"Data": [], "Total": 5}` for page 1 is refused; a page past the last unit is empty). Every error about an answer names the request, as K3's network errors do: `GET <url>: …` (absolute, with the query, userinfo redacted). An empty body or 204 is `MastrParseError` `GET <url>: empty response body.`, a body that isn't JSON `GET <url>: the answer is not valid JSON` (with `(expected JSON, got Content-Type "text/html")` for a maintenance page); a number JSON.parse can't carry exactly (past 2^53 one that doesn't print as written — `12345678901234567890` would print as `…7000`, while `1e23` passes —, out of a double's range, non-zero but too small, or subnormal — below 2.2250738585072014e-308 — and not printing as written, so `4e-324` (printed `5e-324`) is refused and `5e-324` passes: `firstInexactNumber`) is `GET <url>: the number <N> cannot be represented exactly.` — never a changed value (capacities are decimals below 2^53 and pass). The kit's engine option `bigIntegerKeys` (a set of member names whose numbers are delivered as their exact literal, as a string) exists for a register field past 2^53; mastr declares none, and the one linear scan (`scanNumbers`) does both jobs; anything else `GET <url>: unexpected response shape: expected …` (exit 1) — a broken reply must not print as "0 matches". | `client.ts` `units()`, `engine.ts` `getJson()` |
| **`~or~` is silently truncated** | The search keeps only the part before the first `~or~` and drops every later condition, no error (2026-09-26: `2497` alone and `2497~or~…2498` both 43633). An OR between codes of one dropdown works as a comma list in one value (`Energieträger~eq~'2497,2498'` → 52448). | `filter.ts` `filterProblem()`: the client throws `MastrValidationError`, the CLI's `--filter` parser a usage error |
| **No escape for `~` in a value** | The register splits the filter on every `~`, even inside quotes: `ct 'a~b'` gives the same count as `ct 'a'`, and interpolated input (`Ort~eq~'${input}'`) can add conditions. | `filterProblem()` names a `~` inside a quoted value; library callers use `buildFilter()`, which quotes values and refuses a `~` |
| **Malformed filters are misread, not refused** | A spec that is not `FilterName~op~value(~and~…)*` goes through: `foo` or a dangling `~and~` gives the unfiltered set, an unknown or upper-case operator (`gte`, `EQ`) 0 rows, `Ort~null` without `''` is ignored. | `filterProblem()` checks the shape the register splits on `~` (FilterName, known lower-case operator, value, `and`) before any request. |
| **Unknown FilterNames and codes are ignored** | A FilterName the category doesn't have (a typo, another case, a name of another category) is ignored: the unfiltered set, exit 0 (live 2026-10-05: `energieträger~eq~'2495'` → all 9 562 366). An unknown dropdown code gives 0 rows; a label (`'Wind'`) or junk in a comma list `{"Error":true}`. | `client.ts` `checkedFilter()` → `filter.ts` `resolveFilter()`: every name (case-insensitively, then written the register's way) and every `eq`/`neq` dropdown code is checked against `filterColumns()` (fetched once per client and category and kept for an hour; a failed fetch is not kept) before the unit request; `MastrValidationError` with "did you mean". `allowUnknownFilters: true` skips it. Query keys other than `page`/`pageSize`/`sort`/`filter` (`filtr`, `__proto__`) are refused too |
| **Repeated options** | commander keeps the last of a repeated option: `--filter A --filter B` sent only `B` ("solar in Bavaria" became every unit in Bavaria, 2 042 883 instead of 1 456 625). | `shared.ts`: `parseFilter` joins repeated `--filter`s with `~and~`; every other value option is wrapped in `once()`, a repeat is a usage error |
| **Charset** | The register sends `application/json; charset=utf-8`; a mirror or re-encoding proxy may not. | `engine.ts` `getJson()` decodes by the declared charset (`TextDecoder`, BOM dropped). Text is never changed silently: bytes not valid in the charset, and a lone surrogate written as a JSON escape (`\ud800`, which `jq` refuses, and with it the whole output), become U+FFFD, and the engine option `onWarning` gets `GET <url>: N characters of the answer were not valid text (invalid bytes or a lone surrogate) and replaced with U+FFFD.` — the CLI's `WARN` record of `mastr.api`; the run succeeds; a body too large to become one string (512 MB and more, possible only with `--max-response-bytes 0`) is a `MastrParseError`, `GET <url>: the answer is too large to read as text (N bytes; the longest string is 536870888 characters).`, not "Unexpected error", and an error status with such a body keeps its `MastrApiError` without the body; an unknown label is `MastrParseError` `GET <url>: unsupported response charset "…".` |
| **FilterNames match exactly** | A FilterName with a decomposed umlaut (macOS input), a leading/trailing space (`~and~ Bundesland`) or two spaces in a row is ignored like an unknown one: the unfiltered set (live 2026-10-05: 9 562 366 instead of 6 545 851). The register composes a decomposed value (`'Mu\u0308nster'` = `'Münster'`) and trims a dropdown code (`' 2495 '` = `'2495'`), but **not a text value**: `' Münster '` matched nothing (live 2026-10-21: 0 instead of 27 181). | `filter.ts` `normalizeFilter()`/`normalizeFilterName()` (NFC, trim, one space; operators and `and`s trimmed; whitespace outside a quoted value dropped, so `'Münster' ~and~…` isn't misread as a value holding `~`); `units()` and `buildFilter()` send the normalised spec, the CLI's `--filter` parser checks it. Every value is free text (decision D8, 2026-10-21; it was sent as typed before, P60): `normalizeFilter()` sends it trimmed inside its quotes and in NFC (`normalizeText`), and `filterProblem()` refuses one that is only invisible characters or holds a control, format or half character (`textProblem`), on the `--filter` spec and in `buildFilter()` alike — the DSL's structure is checked, never rearranged |
| **Microsoft dates** | Dates are `"/Date(ms)/"` strings, not ISO (the offset form `/Date(ms+hhmm)/` is accepted too; not seen live). | `parseMsDate()` (null for an out-of-range value) / `isoifyDates()` via `formatMastrDate()`: date-only values (UTC midnight, live 2026-10-06) → `YYYY-MM-DD`, timestamps → `Europe/Berlin` with offset (Intl, so DST follows the tz database; UTC `Z` fallback for years outside 1–9999 and pre-1893 local mean time); CLI `--iso-dates` |
| **No aggregate endpoint** | `AggregateResults` is null; there is no server-side capacity sum — only the `Total` count. | documented; `MastrClient.count()` (the CLI's `--total`) returns the count with a one-row request, but there is no sum |
| **Wide, category-varying rows** | ~90 fields; a solar unit carries columns a gas consumer lacks. | `MastrUnit` types the common fields + an index signature |
| **Withheld data** | Natural-person and confidential data are not published (operator names anonymised; some location data withheld for units < 30 kW). | documented; fields are optional/nullable |

The engine sends `X-Requested-With: XMLHttpRequest` (the endpoint is an XHR backend).
Redirects are **not** followed — a 3xx (e.g. a wrong base URL bouncing to a portal
page) surfaces as an error and maps to the usage exit code.

**Custom transports.** The engine enforces the transport contract itself, so the
documented limits hold for a `fetch` or `node:http` transport too. Every call runs under
the overall `timeoutMs` deadline: the request carries an `AbortSignal`
(`HttpRequest.signal`, honoured by the default transport) that fires at the deadline, aborted
with the timeout error as its reason, and the call rejects then whether the transport stops or
not. The default transport stops with the signal's reason, and for a signal some other caller
aborted (the MCP server's tool call: its deadline, a cancellation) it says "Request aborted by
its caller before it finished", never a timeout it didn't have. `maxResponseBytes` is checked on
the body any transport returns (the message names `--max-response-bytes` too). The default
transport joins small chunks as they arrive (at 1024 chunks or 64 KiB), so the memory an
answer holds follows its bytes, not the number of chunks a server sends: a Buffer per one-byte
chunk held about 210 bytes of heap each. A body may be
a Buffer, any `ArrayBuffer` view (fetch's `Uint8Array`, from any realm) or an `ArrayBuffer`;
headers a plain record in any case, a `Headers` object or a `Map`. Whatever a transport
throws, and a response without a valid status, headers or body, becomes a
`MastrNetworkError` that names the request — `GET <url> failed: <reason>` (userinfo redacted)
for a timeout, the size cap, a refused connection, a DNS failure and a reset alike, the
original kept as its `cause`; a reset reported as `ECONNRESET`/`EPIPE`/`ECONNABORTED` or undici's
`UND_ERR_SOCKET` anywhere in the `cause` chain is retried like a 503.

**Credentials in the base URL.** A `user:password@` in `--base-url` (a mirror behind a
login) is sent as HTTP Basic auth and never printed. `run()` starts with
`withRedactedOutput(deps, argv)`, which builds the log too: the log replaces the secrets in
each record's *message*, before the record is cut and escaped, and writes it to the raw
stderr, so the frame (time, level, topic) is never touched and a password with DEL, C1 or
bidi characters is matched in its raw form. `redactionFor(argv)` collects the exact userinfo of every URL argument and of
the value part of every `--opt=value` token, and of every URL that starts inside an argument
(`urlsWithin`: a `--filter` value `Ort~eq~'https://u:pw@host'`, a padded or mid-phrase one, a
`--sort` spec) (`credentialsIn`, which also handles values that don't parse as a URL), plus its
percent-encoded form, which an error record's request URL carries. Each `://` is found with
`indexOf` and its scheme by walking back, so the search stays linear in a long argument, and at
most 64 URLs are read from one argument. Only a value that starts with a scheme counts (a bare `a:b@c` is a
search text, a sort key or a User-Agent as often as a credential), except as the
`--base-url` value, where a scheme-less `user:pw@host` is still read as one. It redacts those strings, raw and
JSON-quoted, from every line the CLI prints — commander's usage errors echo rejected values,
and a pattern can't delimit a password holding a space, quote, `#`, `?` or `/`. The forms
a server echoes a userinfo back in are replaced too: the `Basic` value and the decoded
`user:password` on stdout and stderr, the password alone (4 characters or more) on stderr
only, since it may well occur in the data. A userinfo without a password (`https://TOKEN@host`,
`TOKEN:@host`) is a token: the user name takes the password's place (Node sends it as Basic
`TOKEN:`).
`redactUrl` falls back to the same exact-string redaction for a value that doesn't parse.
In the library the engine keeps the base URL and the default headers in real `#private`
fields, so `console.log(client)`, `util.inspect` and `JSON.stringify` never show them, and
it scrubs the base URL's userinfo (raw and percent-decoded, as typed and as WHATWG sends it)
and the forms a server echoes it back in (the `Basic` value, the decoded `user:password`, the
password alone from 4 characters, a token user name in its place when there is no password:
`echoedCredentialForms`; each also percent-encoded and as a
JSON string spells it) from error bodies and details, `Errors` envelopes, the filter check's
quotes of the filter-columns reply, an answer's Content-Type and charset, transport error text
and the `cause` chain it attaches. A detail is scrubbed again once decoded (each `Errors`
string before it is cleaned and cut), since a JSON escape (`\u00e4`, `\"`) hides an echo from
the scrub of the body as sent; a secret is replaced whole, a password with an inner space too.
`MastrApiError.body` stays as sent unless its decoded text still holds an echo behind an escape,
and then is the decoded JSON written again with it replaced by `***` (`""` for a body too
deeply nested to write again); the body of an HTTP 200 error envelope is the decoded answer
written again, scrubbed in that spelling.

A base URL (`--base-url`, and the environment variable where the CLI reads one) is read as
a URL however its scheme is typed (`typedUrlCredentials`): missing (`alice:pw@host`) or
mistyped (`http//alice:pw@host`, the colon left out, whose userinfo is everything between the
first slashes and the last `@`), so commander's echo of a refused one shows no password.

The client validates its own inputs before any request, for library callers the CLI's
parsers don't cover: an unknown category, `page` outside 1..`MAX_PAGE` (1 000 000),
`pageSize` outside 1..`MAX_PAGE_SIZE` (5000), a `sort` that is not `FieldKey-asc|desc`
(several joined by `~`; `sortProblem`, a token: sent trimmed and NFC — live 2026-10-21 the
register sorted `Bruttoleistung-desc ` with a trailing space and `Bruttoleistung-down`
ascending, and `Bruttoleistung` not at all, silently) and a malformed filter throw
`MastrValidationError` (`Invalid <name>: expected …, got <v>.`). The client
constructor range-checks the engine options the same way (`intRangeProblem`):
`timeoutMs` 0..`MAX_TIMEOUT_MS`, `maxRetries` 0..`MAX_RETRIES` (10),
`retryDelayMs` 0..30 000, `maxResponseBytes` a non-negative integer — a negative, `NaN` or
fractional value would otherwise silently disable the timeout or the size cap. The
CLI's `--max-retries` parser reads the same exported `MAX_RETRIES`. `userAgent` and
every `defaultHeaders` value must pass `headerValueProblem` (not blank, Latin-1, no
control characters but tab; `defaultHeaders` names must be tokens), so a CR/LF never
reaches a custom transport; `--user-agent` uses the same rule. The default transport
turns a header Node still refuses into a `MastrNetworkError`, never a raw `TypeError`.
The constructor checks `baseUrl` with the exported `validateBaseUrl` (`baseUrlProblem`:
blank, surrounding or inner whitespace or control characters, not an absolute
http(s) URL, a query or fragment, a backslash — WHATWG reads it as `/` in an http(s) URL, so
it ends the host, and `https://u:pw@a.example\@b.example` sent the credentials to one host
while a text-based reading named another —, a `%` in the userinfo that isn't an escape — Node
would fail to decode it for the Authorization header at request time —, and a scheme not
followed by exactly `//` and the host: WHATWG repairs `http:host`, `http:/host` and
`http:///host` into `http://host` silently) and throws `MastrValidationError` — a configuration
error, not a `MastrNetworkError`, which stays for transport failures (the default
transport still gates the scheme per request). No reason echoes the value. It runs on the raw
value: `new URL()` would trim whitespace and repair slashes silently. The engine then requests
the base URL as WHATWG parses it (`new URL(baseUrl).href`, trailing slashes stripped: the host
lower-cased, a default port dropped), the reading every check makes, so a custom transport that
reads the URL as text reaches the same host. `credentialsIn` reads a userinfo the same way:
after the slashes and backslashes a special scheme (`http(s)`, `ws(s)`, `ftp`, `file`) skips,
up to a backslash too. `--base-url` uses the same rule. Wrong types are `MastrValidationError` too, never a raw `TypeError`: options that
aren't an object, an unknown option key (`timeout` for `timeoutMs`, with a "did you mean"),
a `transport` or `sleep` that isn't a function, `defaultHeaders` that isn't an object, a
query that isn't an object, a filter that isn't a string (`null` counts as "none" for
options and queries). Server text in an error message is cut at 500 characters
(`MAX_DETAIL_LENGTH`), a text body's snippet at 200, never inside a surrogate pair
(`cutText`), so the message stays well-formed; `MastrApiError.body` keeps all of it.
Any other value an own message quotes from a server answer or a caller's input (a
FilterName, a dropdown code, a filter part, a query or option key, a charset) is cut at
`MAX_QUOTED_LENGTH` (200, `cutForMessage` in `errors.ts`), so `err.message` stays bounded
for a library caller. The filter check (`resolveFilter`) quotes the register's own
filter-columns reply — FilterNames in a "did you mean", dropdown codes and labels — through
`serverTextForMessage` (exported from `engine.ts`): `sanitizeServerText`, then cut at 200,
and the list of codes at 500. `sanitizeServerText` reads at most the first 16 384 characters of
its input and cleans them with linear regex replaces: whole escape sequences (CSI, a terminated
OSC/DCS control string, a short `ESC` sequence) go first, then C0 but TAB–CR, DEL, C1 and every
format character (Cf: bidi controls, zero-width characters, a soft hyphen), then whitespace
folds to one space; a control string ends at another introducer. One `+=` per character over a
16 MB error detail exhausted a small heap. Text an answer is rebuilt from — the repair of lone
surrogate escapes, the quoting of `bigIntegerKeys` members — is collected in a `TextBuilder`
(`errors.ts`), joined in batches, never one string node per piece. A hostile reply's line break used to forge log records, its
ESC/OSC sequences reached the terminal, and a 200 000-character label made a 300 KB record.
`filterColumns()` and the `filters` command keep the values as the register sent them. `count(category, { filter, sort })` refuses `page` and
`pageSize` (`countQueryProblem`): the count is the same on every page.

**The library owns every input rule.** A rule is a pure, exported `…Problem(value)`
function (the reason a value is invalid, or `undefined`), in `validate.ts` or next to
the code it guards (`filterProblem` in `filter.ts`). Every value that goes into a request
passes one rule for its kind (the kit's D8): `tokenProblem`/`normalizeToken` for what the
register compares exactly — a FilterName, a sort key, a dropdown code (trimmed, NFC; refused
when blank or only invisible characters and combining marks, with a lone surrogate, or with any
control or format character: a zero-width space, a soft hyphen, a bidi control);
`textProblem`/`normalizeText` for free text (the same, but TAB/LF/CR and ZWJ/ZWNJ are allowed
inside); `splitList`/`listProblem` for a comma list (per item; an empty item refuses the list).
A refusal quotes the value with `quoteValue` (`errors.ts`): JSON-quoted, cut at 200 characters,
and DEL, C1, U+2028/2029, lone surrogates and every format character escaped (`\u200b`), so a
refused name never prints like the one it was refused for; commander's own echo of a rejected
argument is escaped the same way (`escapeTerminalText` in `run.ts`). The library enforces it with
`assertValid(name, value, problem)`, which throws `MastrValidationError` with
`Invalid <name>: <reason>` before any request (constructors throw, async methods
reject). The CLI's commander parsers call the same function and turn the reason into a
usage error; a `MastrValidationError` raised during an action exits 2 and is
logged as an `ERROR` record of `mastr.cli`. Parity tests (`parity()` in `apps/cli/test/helpers.ts`) send one input
through `run()` and through the library on one mock transport and expect the same
outcome.

## Testing

`node --test` on each workspace's compiled `dist/test/`. The client's tests are in
`packages/client/test/` (`query`, `http`, `engine`, `client`, `filter`, `types`, `operations`), with
the transport helpers and the fixtures (`helpers.ts`, `fixtures.ts`, and the mock register
`register.ts` with its live recordings `live-register.ts`, see [MCP server](#mcp-server-appsmcp));
everything that drives the CLI is in
`apps/cli/test/`, and `apps/cli/test/helpers.ts` re-exports the client's helpers next to the
CLI's own. Notable coverage:
- `query.test.ts` — the builder **sends empty-string values** (`sort=&group=&filter=`),
  the linchpin of the null-request fix.
- `client.test.ts` — `units()` ALWAYS sends the full Kendo param set; category routing;
  the `Errors` envelope throws; `parseMsDate`/`isoifyDates`/`formatMastrDate` (incl. the
  2024 DST edges).
- `types.test.ts` — every optional field of the exported option and query types is
  `?: T | undefined` (a consumer compiled by `tsc` with `exactOptionalPropertyTypes`, which
  starts a process: 30 s), and an option given as `undefined` means its default.
- `cli.test.ts` — the 4 commands, paging bounds, `--total`, `--iso-dates`, the `filters`
  command, and the hardening guards (control-char UA, empty base URL, bounded retries).
- `output.test.ts` — rendering (`output.ts`): too deep / too large to print and the probed
  `--compact` hint, the compact path choice, chunked escaping, the stdout writer for a
  redirected file.
- `log.test.ts` — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`); the CLI-level checks are P23's.
- `conformance-p*.test.ts` — the checks shared across the `*-cli` repos (fix plan
  2026-10-06; only the adapter block at the top is repo-specific): P1/P2 credential
  redaction, P4 base-URL rules (the P19 env-var case is skipped: mastr reads no environment
  variable), P5 the transport contract, P6 the retry floor (a `Retry-After` above 30 s is
  not retried, the error names the wait), P7 pipes (spawns the built bin), P8/P9/P13
  charset, envelopes and error classes, and **P10 strict filters**, written here first: an
  unknown, misspelled or `__proto__` key or FilterName, arrays and NaN, unnormalised names,
  a repeated `--filter` and a repeated single-value option. Test helpers answer the client's
  filter-columns request from `fixtures.filterColumns` (`registerResponder`, `withColumns`).
  **P20** the plain-`http:` warning (follow-up round 2026-10-06): one `WARN` record of
  `mastr.http` on stderr for a remote `http:` base URL, naming the host and, without printing them, the
  URL's credentials; none for `https:`, loopback or `--help`; stdout unchanged; the library
  exports `cleartextProblem` (the env-var and other-secret cases are skipped: mastr reads no
  environment variable and sends no key). **P21** README links: every relative link in
  `README.md` (shown on npmjs.com) must target a file `package.json` `files` ships
  (`DATA_LICENSE.md`, `LICENSING.md`, `CONTRIBUTING.md`, plus README/LICENSE); the other
  documents are linked as `https://github.com/maschinenlesbar-org/marktstammdatenregister-cli/blob/main/<path>`.
  **P24** the input corpus (kit rollout 2026-10-21, D8/D10 since the fix round): every text
  and every token that goes into a request is sent canonical or refused (visibly), alike on the
  CLI and in the library; mastr's inputs are a `--filter` value (text), a FilterName and a
  `--sort` key (tokens); it has no list option. The adapter leaves the filter-columns requests
  out, so "before any request" means before the unit request. **P25** the
  response corpus: a number a double can't carry exactly, and an empty answer, are errors
  (exit 1, an ERROR of `mastr.api`), never a changed value. Both adapters use `kitParity`
  (`apps/cli/test/helpers.ts`), `parity` in the kit's shape; P25 also checks that an answer
  error names the request and the (empty) `bigIntegerKeys`. **P26** output integrity: mastr has
  no `-o` (`HAS_OUTPUT_OPTION = false`), so only its stdout case runs — stdout redirected to a
  file and cut short (`ulimit -f`) is exit 1 with an ERROR of `mastr.output`. **P27** big and
  odd answers (spawns the built bin under a small heap: 30 s): a large flat answer prints with
  `--compact`, 20 MB of DEL prints escaped, 90 MB of DEL is "too large to print", an answer in
  two million one-byte chunks is read under a 256 MB heap, and a lone surrogate or invalid
  bytes become U+FFFD with a WARN of `mastr.api`.
  **P28–P31** (security audit 2026-10-27, reference `create-cli-template`). **P28** hostile
  error answers: a number with a long run of zeros is refused in linear time, an error answer of
  unterminated control-string introducers is cleaned in linear time, a 16 MB error message ends
  in one ERROR record and six million lone surrogate escapes are repaired under a 128 MB heap
  (the bin, 30 s), and the base URL's credentials are scrubbed from decoded server text (JSON
  escapes), from the `Errors` envelope of an HTTP 200 answer (`quotedBody`) and from a 302
  (mastr follows no redirect and names no Location: `REDIRECT_ERROR` is `HTTP 302`). **P29**
  base-URL credentials: a token userinfo scrubbed in every echoed form, a backslash and a scheme
  not followed by `//` and the host refused without echoing the password, requests to the
  parsed host, linear stdout redaction; its glued-URL case is skipped (mastr's stdout redaction
  is by exact match of argv's userinfo, no pattern pass over the answer). **P30** output links:
  skipped (no `-o`). **P31** the release pipeline (no adapter).

Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
redacted) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
`mastr.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only, whole
seconds, ms under 1 s). Tests: `apps/cli/test/retry-log.test.ts`.

## Conventions to keep

- **Zero runtime HTTP deps**; strict TS + ESM; passes on Node 22/24/26 (`engines`: Node.js 22.12 or later, the floor commander 15 declares).
- **Plain `http:`** (`engine.ts` `cleartextProblem`, called once per run by `shared.ts`
  `action()` before the client is built): a remote `http:` base URL gets one
  `WARN` record of `mastr.http` on stderr; stdout and the exit code don't change.
- **Exit codes** (`run.ts`): help/version → 0; usage → 2; 404 → 4; network → 6; other → 1.
- **Closed pipes** (`io.ts` `handleOutputErrors`, installed by the bin shim before `run()`):
  an EPIPE on stdout (`| head`, `| jq` stopping early) exits 0 quietly — so does ENOTCONN,
  which is what a socket stdout reports when its reader has gone (a Node parent with piped
  stdio on macOS) — any other stdout
  error is an ERROR record of `mastr.output` (`Could not write to stdout: …`, in the format
  argv asks for: `processLogger`) and exits 1; an EPIPE/ENOTCONN on stderr is ignored, so a failed run
  keeps its own exit code (`2>&1 | true` after a usage error still exits 2). A stdout closed
  with `>&-` can't be told apart from `> /dev/null` (Node reopens the closed descriptor on
  `/dev/null`), so that run exits 0. stdout redirected to a regular file (`> out.json`) is written
  with every byte or an error (`stdoutWriter`: Node's stream ignored a short write, so a
  file-size limit or a full disk cut the output with exit 0): EFBIG or ENOSPC is that ERROR
  record and exit 1 (P26).
- Retry transient `429`/`503` (and reset connections, `isTransientNetworkError`) up to
  `maxRetries`, waiting `retryDelayMs * attempt` (200 ms, 400 ms, …) or the `Retry-After`
  (seconds or an IMF-fixdate, `parseRetryAfter`) when that is longer — the backoff is the
  floor, so `Retry-After: 0` or a past date never makes a burst. A `Retry-After` above
  `MAX_RETRY_AFTER_MS` = 30 s is not retried: the `MastrApiError` comes at once and names the
  wait the server asked for (retrying sooner won't help; the choice of most `*-cli` repos, and
  the MCP server's limiter pauses a host for at most 30 s too). `retryDelayMs` is at most 30 000. Only
  `http:`/`https:` base URLs.
- **Scaffold origin:** scaffolded from `entgeltatlas-cli` (GET + query transport); the
  X-API-Key auth machinery was stripped because MaStR's public search needs no auth.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/marktstammdatenregister-mcp` (bin
`mastr-mcp`), released in lockstep with the CLI: `npm run bump` bumps every published app under
`apps/` together, one version, one tag. Its npm README is the root `MCP.md` (prepack packs
`<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions, with their traps built in. `findFilterCodes` (mastr-filters): a category's columns with their operators and sort keys, one column with its codes, or the codes whose label matches (exact labels first: "Sachsen" before Niedersachsen). `countUnits` and `searchUnits` (mastr-search) take structured filters and build the register's grammar (`buildFilter`): energy source and Land by name, alias or code (`fold`: case, umlauts, punctuation; `ENERGY_ALIASES`, `STATE_ALIASES`; a word that means several sources, gas or coal, is an alias of each, so the answer is `ambiguous` with them; a comma list is one value, never `~or~`), place, municipality and district matched whole, postcode exact or by its start, operator by part of its name or its ABR number, capacity and date bounds inclusive (the register's `gt`/`lt` are strict: at least 5000 kW is `gt '4999.999'`, from a day is `gt` the day before; checked live; a day bound at the calendar's end, 0001-01-01 or 9999-12-31, sends no condition, since it restricts nothing and the day past it is no date the register reads), and `Betriebs-Status~eq~'35'` unless `status` says otherwise, said in every answer. A label that fits several codes is `ambiguous` with the candidates. `countUnits` counts per code of one dropdown (`by`, at most 20 counts, one request each, one after the other; `by` Betriebs-Status counts every status unless `status` is given, and then the total and the group count that status; `by` takes a column's name, part of it or an English or plural name, `BY_ALIASES`: state, Bundesländer, energy source; `Land` is the register's country column and its count says so) and sums capacity here (`sumCapacity`: the register ignores Kendo's `aggregate`, checked live, so the units are read in pages of 2,000 rows, about 8 MB each, up to `maxSumUnits`; beyond that, no sum and a reason; each unit is counted once by its number, and when the pages held fewer units than the count, no sum either, never a part of one). `searchUnits` sorts by the category's key (`SORT_KEYS`: capacity is `Bruttoleistung`, `Erzeugungsleistung` or `MaximaleGasbezugsLeistung`; stromverbrauch has none) and reads an offset off the page grid from two pages; it gives no `nextOffset` past `MAX_OFFSET` (1,000,000, the last offset it takes), with a note to narrow the filter or sort the other way. `getUnit` (mastr-unit) takes the category and the filter column from the number's prefix (SEE, SSE storage, EEG, KWK, SVE, GEE, GVE; ABR operators, SNB and GNB grid operators, SGE permits and location numbers are refused with what to search instead), checks the rows are of that number (a row of another one, the register having ignored the filter, is a `MastrParseError`, never another unit's record) and reads the record (`readRecord`: ISO dates, the grid operator's HTML links stripped: one per grid operator, a large plant has several, their numbers joined with ", "; a value with other text besides the links is left as it is, in one linear pass, `＆` as `&`, empty fields left out). The filter columns come from the client's cache (`cachedFilterColumns`, one request per category and client and hour, `FILTER_COLUMNS_MAX_AGE_MS`, so a long-running server learns a code the register adds; shared with the filter check; the fetch carries the signal of the MCP server's call that started it, so a lone call's lookup ends with the call; a call waiting for a fetch that fails on the network, the starter cancelled or at its deadline, fetches once more on its own instead of failing with the starter's error), checked (`columnsOf`): a list without a column the category has (`knownColumns`, checked live) or a status, Land or energy-source dropdown without codes is the register's odd answer, a `MastrParseError` that says so, and the kept list is dropped (`forgetFilterColumns`), so the next call asks again; `filterColumns()` refuses an empty list. Kept, such an answer failed every later call of the server's process with errors blaming the input. Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the four tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence (dl-de/by-2-0 with the attribution DATA_LICENSE.md asks for and "eigene Bearbeitung"), the hints the server's messages give. `maxSumUnits` is `--max-pages` × 2,000. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`MastrClient` as `Client`, `MastrError` as `ClientError`, `MastrNetworkError` as `NetworkError`, `apiBase`). `apiBase` is the base URL (default `https://www.marktstammdatenregister.de/MaStR`), so a result's `source` is the register's endpoint, `Einheit/EinheitJson/GetErweiterteOeffentlicheEinheit<Category>` or `…/GetFilterColumns…`; the filter sent is in `searched.filter`. This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop; never here, since this client follows no redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait, so nothing is worked around here.

The server reads at most 16 MiB per upstream answer (the kit's `MAX_UPSTREAM_BYTES`): a unit row
is about 4 KB, so the tools read at most 2,000 rows per request (a page of `searchUnits` at most
100). The register answers fast (a count over all 6.5 million solar units in about a second,
2026-11-19).

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../marktstammdatenregister-cli` (run in create-cli-template; `--check` lists
the drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the kit's
`harness.ts`). The rules every server follows are the shared conformance tests `conformance-m1-…` to
`conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin, stdio with the built bin,
config, limiter, result shaping, drain, call errors, MCP.md, credentials, the HTTP bearer token of
`--auth-token-file`: `auth.ts`, required where `api.ts` exports `HTTP_NEEDS_AUTH_TOKEN = true`, for
an API called with a personal account), each with an adapter block naming this repo's calls and mock
answers (this API needs no credentials, so the credentials tests are skipped); `tools.test.ts` holds
this server's own (the four tools, the traps). The mock register is the client's `test/register.ts`
(`registerOf`, `sampleRegister`, `unit`): the live filter columns of the four categories
(`test/live-register.ts`, recorded 2026-11-19, the two longest dropdowns cut to 25 codes) and rows
built from one live row per kind (a wind unit in the Saarland, a natural person's PV unit, a home
battery, a consumer, a biogas plant, a CHP plant), filtered the way the register filters (split on
`~`, dropdowns by code, `gt`/`lt` strict, dates by day, `eq` on text the whole text), sorted and
paged, so a use case that sends the wrong condition gets the wrong rows. The stdio tests start the
built bin (30 s each). `tools/interop/` checks the built server against the official client 2.5.0
(stdio and HTTP; legacy, auto and pinned 2026-07-28) in ci.yml's `interop` job; it has its own
lockfile and is never installed by the workspace, release or publish runs; the calls it makes and
the mock's answers (recorded live) are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian
13, `nonroot`, uid 65532), so the image holds exactly the files npm users get. The base,
BuildKit, the test registry, skopeo (local runs only), syft and grype are pinned in `pins.json`;
bump them in the deps round. A Node or Debian security fix reaches the image only through a new
base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error (exit 6), one request to a mock upstream (`smoke.json`: `filters gasverbrauch` against the recorded columns), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked;
on macOS port 5000 is often taken by the AirPlay receiver, hence 5055):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5055:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5055/marktstammdatenregister-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5055/marktstammdatenregister-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/marktstammdatenregister-cli` and `…/marktstammdatenregister-mcp`
(with the run's `GITHUB_TOKEN`), each checked first against the immutable release
(`gh release verify-asset`) and the provenance `release.yml` signed for that tag
(`gh attestation verify`). `apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins
these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill. In a container
the CLI reads the cgroup limits (`limits.ts`): under a memory limit the default
`--max-response-bytes` is an eighth of it, under a pids limit below 12 it refuses before any
request, and a leading program name (`docker run <image> mastr filters stromerzeugung`) is
dropped.

## Website

The project website — <https://maschinenlesbar.org/marktstammdatenregister-cli/> in
English and <https://maschinenlesbar.org/marktstammdatenregister-cli/de/> in German —
is built from `site/` with [Jekyll](https://jekyllrb.com/),
[banira](https://sebs.github.io/banira/) web components and [Fylgja](https://fylgja.dev/) CSS,
and deployed by `docs.yml` together with the TypeDoc API reference under `/api/`. Its content
comes from this repository: the README intro and quick start, the command tree of the built CLI
(`site/scripts/cli-reference.mjs`), `Usage.md`, `GLOSSARY.md` and its German version
`GLOSSARY.de.md`, the skills, and the skill examples in `EXAMPLE.md` and `EXAMPLE.de.md`. The
only repo-specific files are `site/_config.yml` (which also says where the published manifest
and the built program are: `manifest: apps/cli/package.json`, `program:
apps/cli/dist/src/cli/program.js`) and `site/_data/project.yml` (the German intro and the
access requirements); the rest of `site/` is identical in every maschinenlesbar.org
CLI, so change it in all of them together. When the README intro changes, update the German
intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/marktstammdatenregister-cli/
```

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `mastr.<area>`. `--log-format text` (the default)
writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The areas are `cli` (usage errors, commander's messages, unexpected errors),
`api` (the register's answers: HTTP errors, the `{"Error":true}` and `Errors` envelopes
with HTTP 200, a malformed answer — a `MastrParseError`: bad JSON, the wrong shape, an empty
body, an unknown charset —, the notes on an empty answer with `--sort` or `--filter`, and the
`WARN` for text replaced with U+FFFD), `http` (the connection: network errors, the size-cap hint — "Lower --page-size or raise
--max-response-bytes" for a unit page of more than one row, only "Raise --max-response-bytes"
for the filter columns and for `--total`, read from the request the error names —, the
cleartext warning) and `output` (a failed write to stdout; an answer that can't be printed, an
`OutputError`: `The answer is nested too deeply to pretty-print[; try --compact].`, `… too large
(more than 536870888 characters of JSON) to print.`, `… nested too deeply for --iso-dates.`; the
hint only when `--compact` prints this very answer, which is probed; and `The answer is too large
to print (N characters once its control characters are escaped).` when escaping DEL, C1 and bidi
controls as `\uXXXX` would pass V8's longest string — the escaping is measured first and built in
64 Ki chunks, so 20 MB of DEL prints within a 512 MB heap). A failed write to stdout other
than a closed pipe (`handleOutputErrors`, in the bin shim, outside `run()`) is an ERROR
record of `mastr.output` (`Could not write to stdout: …`), and the shim's last-resort
`Unexpected error: …`, should `run()` itself ever reject, an ERROR of `mastr.cli`, both in
the format argv asks for and redacted like the run's log (`processLogger`). Code logs through `logOf(deps)` and never writes diagnostics with
`io.err` directly. `run()` builds the logger from argv before commander parses it
(`logFormatFromArgv`, used only for the records of a parse error: the first `--log-format`,
skipping the value of each of the program's own value options; a `preAction` hook then
sets the format commander parsed, so `--user-agent --log-format=jsonl` logs text), so
commander's own usage errors are records too: its `error: …` an ERROR of `cli` (a
`(Did you mean …?)` line joined to it), the help it shows after one an INFO record per
line, and the program run with options but without a command (`mastr --compact`) an ERROR
"missing command: `mastr <subcommand>`" before that help, so every failed run has an ERROR
record (`writeCommanderErr`). `run.ts` replaces commander's built-in `help [command]` with
its own `help [command...]` (`addHelpCommand`, in `configureTree`, so the tree the website
documents is unchanged): it walks every name, and an unknown one is reported like
`mastr nope` (`error: unknown command 'nope'`, exit 2), where the built-in one showed the
root help after a "missing command" error that never named it. The log is built with the run's redaction
(`withRedactedOutput`), which replaces a secret in the message only, before it is
escaped: the frame is never touched, and a secret is kept out of the log in either format.
Node's own process warnings (`NODE_TLS_REJECT_UNAUTHORIZED=0`) are WARN records of
`mastr.cli` too: the bin shim installs `installWarningLog`, which removes Node's default
`warning` listener and logs `(node) <name>: <message>` through `processLogger(argv)`.
In `defaultDeps` a record waits for stdout (`stderrAfterStdout`): it is held while stdout
has a backlog and written, in order, once it is gone, so with `2>&1 |` and a slow reader
it never lands inside the data. `CliDeps.now` makes the timestamps
testable. stdout carries data only. Conformance test P23 checks all of this, and its body
is shared across the *-cli repos.
