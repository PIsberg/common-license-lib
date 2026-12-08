# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.7.0] - 2026-12-08

A build and release-pipeline release with no change to the library's API or behaviour. The jar is
built from the same sources as 0.6.0. What changed is how it gets to Maven Central: `publish.yml`
now deploys on a pinned Maven 3.9.16 after the runner image's Maven 3.10 got the v0.6.0 bundle
rejected twice, and every pull request now builds and checks the Central bundle. Build and CI
dependencies are on their latest stable releases.

### Changed

- **`publish.yml` deploys on a pinned Maven 3.9.16.** The runner image's Maven moved to 3.10, under
  which `central-publishing-maven-plugin` 0.11.0 zips the resolver's `maven-metadata-local.xml` and
  `_remote.repositories` into the bundle, and Central rejected the v0.6.0 publish twice. The
  workflow now installs 3.9.16 from Maven Central, checks its SHA-512, and refuses to deploy on any
  other Maven. A `workflow_dispatch` with a `tag` input finishes a release from its existing tag.
- A new `Central Bundle Shape` CI job builds the bundle on every pull request with the pinned Maven
  and checks its layout, so a toolchain change that breaks publishing fails a PR instead of a
  release. CI only: nothing changes in the jar.
- Build and CI dependencies bumped to the latest stable releases: VibeTags processor 1.5.0 in both
  builds (Maven was on 1.4.1 while Gradle had already moved), `github/codeql-action` 4.39.5 for
  `init`, `autobuild` and `analyze` (`upload-sarif` was already there), Gradle wrapper 9.9.3,
  `jacoco-maven-plugin` 0.8.16, `maven-surefire-plugin` 3.6.1, `central-publishing-maven-plugin`
  0.12.0, `actions/setup-java` 6.3.0, `actions/dependency-review-action` 5.0.1,
  `ossf/scorecard-action` 2.6.0, `sigstore/cosign-installer` 4.1.4, `step-security/harden-runner`
  2.24.0. VibeTags 1.5.0 regenerates the same guardrail files as 1.4.1 here (checked with its cache
  cleared). No runtime dependency exists, so nothing changes for consumers of the jar.

## [0.6.0] - 2026-10-10

A correctness and hardening release with no new API outside the `internal` package. Most of the
fixes close a path where input the library did not expect (a non-2xx body claiming
`valid: true`, a Turkish default locale, Unicode digits in a signature, a deeply nested JSON body,
a crafted store subdomain) produced an answer other than the documented one. Two changes move a
failure earlier: non-positive timeouts and a malformed `lemonSqueezyStoreSubdomain` now throw at
configuration time instead of on every `check()` or `checkoutUrl(...)` call.

### Changed

- Build and CI dependencies bumped to the latest stable releases: VibeTags processor 1.4.0
  (Maven was on 1.3.8, Gradle had drifted to 1.3.2 and generated different guardrail files),
  JUnit 6.1.3 in the Gradle build and the downstream modules, Gradle wrapper 9.8.1,
  `maven-compiler-plugin` 3.16.0 / `maven-surefire-plugin` 3.6.0 in the downstream modules,
  `actions/upload-artifact` 7.0.2, `github/codeql-action` 4.38.3, `step-security/harden-runner`
  2.22.1. No runtime dependency exists, so nothing changes for consumers of the jar.
- Dependabot now also watches the Gradle build and the two downstream Maven modules.

### Fixed

- **`LicenseConfig.Builder` no longer writes mock placeholders back into itself.** `build()` with
  `mockMode(true)` stored `"mocked"` in the builder's `keygenAccountId` and `keygenApiKey`, so a
  later `mockMode(false).build()` on the same builder passed the required-field check and sent
  real validations to a non-existent account with a bogus bearer token (which Keygen answers with
  401, denying every customer). The placeholders now live only in the built config.
- **Non-positive timeouts are rejected when configured.** `keygenTimeout(...)` and
  `lemonSqueezyTimeout(...)` accepted `Duration.ZERO` or a negative value, which
  `HttpRequest.Builder#timeout` then rejected on every `check()` with an
  `IllegalArgumentException` instead of a result. The setters now throw
  `IllegalArgumentException` up front.
- **Email classification no longer depends on the JVM's default locale.** Domains were lowercased
  with `String#toLowerCase()`, which under a Turkish default locale turns `GMAIL.COM` into
  `gmaıl.com`: free-mail users were told to buy a license, and an upper-case
  `additionalCommercialProviders` entry failed to remove its domain from the free set. All
  lowercasing now uses `Locale.ROOT`.
- **`additionalFreeProviders` / `additionalCommercialProviders` are IDN-normalized like addresses.**
  Addresses were punycoded before lookup but overrides were not, so `bücher.example` as an override
  never matched, and a Unicode commercial override could not remove the punycode free entry for the
  same domain, inverting the documented "commercial wins" precedence.
- **A deeply nested response body is now a `Denied(NETWORK_ERROR)`, not a thrown `Error`.** The
  in-tree JSON parser recursed once per nesting level without a bound, so a body of a few hundred
  kilobytes of `[` threw `StackOverflowError` out of `check()`, bypassing the fail-closed mapping
  that only catches `IllegalArgumentException`. Nesting is now capped at 256 levels.
- **Only a 2xx response can produce `Allowed`.** `KeygenValidator` and `LemonSqueezyValidator`
  trusted `valid: true` in any response body that was not one of the explicitly mapped error
  statuses, so a 302 or 400 page carrying that flag (an intercepting proxy, a misrouted base URI)
  let the user through.
- **`LemonSqueezyValidator` no longer truncates a non-integral `store_id`/`product_id`.** The
  scope check used `Number#longValue()`, so `"store_id": 42.9` matched store 42. Only integer
  literals count as scope evidence now.
- **Webhook signatures accept ASCII hex only.** `LemonSqueezyWebhook` and `PaddleWebhook` decoded
  hex with `Character.digit`, which also accepts fullwidth and other Unicode digits, so one valid
  signature had many accepted spellings. A consumer de-duplicating deliveries by signature could be
  replayed the same event under a "new" signature. Forgery was never possible; the HMAC comparison
  is unchanged.
- **Checkout identifiers are validated with allow-lists.** `LemonSqueezyCheckout` rejected only
  `.` and `/` in the store subdomain, so `localhost#` built a URL whose host is `localhost`, not the
  store (`?`, `@`, `:` and `\` split the authority the same way). The subdomain must now be a DNS
  label: letters, digits and `-`, at most 63 characters. `PaddleCheckout` now requires `hsc_`
  followed by at least one letter, digit or `_`; whitespace, `\` and `%` used to construct fine and
  then fail on every `buildCheckoutUrl` call. A `LicenseConfig` with a malformed
  `lemonSqueezyStoreSubdomain` now fails at `LicenseGate.of(...)` instead of at `checkoutUrl(...)`.
- The JSON parser rejects `\u` escapes with a sign or non-ASCII hex digits (`\u-001` used to
  decode to U+FFFF).
- `LicenseConfig.toString()` now includes `mockMode`, the one flag that lets every user through.
- **`PaddleWebhook`'s replay check tolerates a receiver clock that runs behind Paddle's.** The
  `maxAgeSeconds` overload rejected any `ts` ahead of the local clock, so a server whose clock was
  one second slow rejected fresh webhooks until Paddle retried them. The window is now symmetric:
  `ts` may be up to `maxAgeSeconds` behind or ahead. The past side, which is where a replay comes
  from, is unchanged.
- **A LemonSqueezy licence bought from a free-mail address no longer covers the whole provider.**
  Under the default `EmailBinding.DOMAIN`, a consumer that forced `gmail.com` commercial with
  `additionalCommercialProviders` let one purchase by `someone@gmail.com` license every gmail user.
  A buyer on a bundled free-mail domain is now matched by exact address under either binding.
- **URL path segments are percent-encoded, not form-encoded.** `KeygenIssuer`'s user lookup and
  the variant id in `LemonSqueezyCheckout` used `URLEncoder`, which turns a space into `+`; in a
  path that is a literal plus, so the value sent was a different value. A space is now `%20`. No
  realistic input hit this (emails rarely hold a space, variant ids are numeric).

## [0.5.0] - 2026-08-06

### Added — Paddle as a second commerce provider, and operator-side Keygen issuance

Paddle Billing has no license engine of its own — no key generation, no validate endpoint — so
the design is *Paddle sells, Keygen licenses*: a buyer checks out through Paddle, and the seller
issues a Keygen license server-side for the same email. The existing `KeygenValidator` /
`Provider.KEYGEN` validation path is unchanged.

- `paddle.PaddleCheckout` — pure URL builder for Paddle's hosted checkout links
  (`https://pay.paddle.io/<hsc_...>` live, `sandbox-pay.paddle.io` sandbox), with `price_id` /
  `user_email` prefill. Mirrors `LemonSqueezyCheckout`; rejects `price_id`/`user_email` smuggled
  through `extraParams`.
- `paddle.PaddleWebhook` — verifies the `Paddle-Signature: ts=...;h1=...` header: HMAC-SHA256 over
  `ts:rawBody`, constant-time comparison against every `h1` rotation candidate with no early exit,
  plus an opt-in replay-window overload (`maxAgeSeconds`, `Clock`). Mirrors `LemonSqueezyWebhook`.
- `keygen.KeygenIssuer` — operator-side fulfilment: ensure a Keygen user exists for the buyer
  email (create, falling back to lookup-by-email on a duplicate), create a license under a
  policy, and return the key. Throws `LicenseException` on failure carrying the HTTP status and
  Keygen's error title only — never the raw response body or the admin token.

`PaddleCheckout`'s URL shape and `KeygenValidator`'s scope key were both corrected against live
accounts after this branch first went in:

- **Checkout URLs have no `/checkout/` path segment.** A hosted checkout created in a real Paddle
  sandbox produces `https://sandbox-pay.paddle.io/<hsc_...>`, not
  `https://pay.paddle.io/checkout/<hsc_...>` as the docs example implied. `PaddleCheckout` now
  takes `LIVE_BASE` or `SANDBOX_BASE` (any other base is rejected) and joins the id directly.
- **Keygen's validate-key scope key is `user`, not `email`.** Keygen rejects `scope.email` with
  HTTP 400 "unpermitted parameter" — it was never a documented scope, and loopback tests only
  pinned this library's own wire shape, so the bug was invisible until a real account existed.
  `KeygenValidator` now sends `scope.user` (Keygen resolves it from an email and enforces it: a
  wrong email yields `USER_SCOPE_MISMATCH`, a bogus key `NOT_FOUND`).
- **`KeygenValidator.apiKey` is now nullable.** `validate-key` is a public endpoint, but a
  made-up bearer token is rejected with 401 before evaluation — so a caller with no real token
  must send no `Authorization` header at all, not a placeholder value. `null` or blank now omits
  the header; the tokenless path still enforces the user scope.

## [0.4.0] - 2026-08-05

### Added — LemonSqueezy can now validate license keys, not just sell them

Before this release the LemonSqueezy integration could build a checkout URL and verify a webhook
signature, but `LicenseGate.check` had exactly one validation path: Keygen. A LemonSqueezy key
handed to the gate was posted to Keygen and denied. Selling on LemonSqueezy therefore required
standing up a webhook that provisioned a second license in Keygen, as
`docs/SELLING_THIS_LIBRARY.md` describes.

- `LemonSqueezyValidator` — online validation against
  [`POST /v1/licenses/validate`](https://docs.lemonsqueezy.com/api/license-api/validate-license-key).
  Fail-closed like `KeygenValidator`: transport failures, rate limits and 5xx map to
  `Denied(NETWORK_ERROR)`, never to an accidental pass.
- `LicenseConfig.Provider` — `KEYGEN` (default) or `LEMONSQUEEZY`. `LicenseGate` builds and
  consults only the selected provider's validator, and `build()` now validates only that
  provider's required inputs.
- `LicenseConfig.Builder.lemonSqueezyStoreId`, `lemonSqueezyProductId`,
  `lemonSqueezyEmailBinding`, `lemonSqueezyBaseUri` and `lemonSqueezyTimeout`.

**`lemonSqueezyStoreId` is mandatory for the LemonSqueezy provider, and the reason is a security
property of the endpoint.** `/v1/licenses/validate` carries no account credential — the license
key is the only input — so it answers for every key issued by every store on the platform. A
validator that trusted `valid: true` alone would accept a license bought from an unrelated
vendor. The store id is checked against `meta.store_id` on every success path, and a missing
`meta` is treated as no evidence and denied. `LemonSqueezyValidatorTest` pins this by asserting a
foreign `store_id` is rejected despite `valid: true`.

Two behaviours worth knowing, both pinned by tests:

- A never-activated key has status **`inactive`** and is **valid**. This validator never calls
  `/activate`, so every unused key is legitimately `inactive`; gating on `status == "active"`
  would reject them all.
- Email binding defaults to **`EmailBinding.DOMAIN`**, matching on the domain of
  `meta.customer_email`. Organisations buy once through a billing address and expect every
  developer on that domain to be covered, so exact-address matching would deny everyone except
  the person who paid. `EmailBinding.EXACT` remains available for per-seat licensing.

### Compatibility

Source- and binary-compatible for existing consumers. `Provider` defaults to `KEYGEN`, so a
config that names no provider behaves exactly as it did in 0.3.0, including the requirement for
`keygenAccountId` and `keygenApiKey`. The `LicenseGate` and `LicenseResult` public surfaces are
unchanged; the new denial cases reuse existing `DeniedReason` constants.


## [0.3.0] - 2026-08-02

First release under PolyForm Noncommercial. Versions 0.2.0 and 0.2.1 remain published under
PolyForm Free Trial and are not affected — Maven Central artifacts are immutable.

### Added
- VibeTags compile-time guardrails (`se.deversity.vibetags:vibetags-processor:1.0.0-RC8`,
  compile scope only). Annotations on the source declare the invariants that were previously
  only prose: fail-closed validation, constant-time signature comparison, secret redaction,
  thread-safety, and the `FreeProviders`/resource-file pair. The processor regenerates the
  managed region of `CLAUDE.md` and per-class rule files under `.claude/rules/`.
- `docs/build-and-test.md`, `docs/invariants.md`, `docs/common-tasks.md` and
  `docs/releasing.md`, so `CLAUDE.md` links to detail instead of restating it.
- `KeygenValidator` constructor overload taking a `productId`. The 5-argument constructor is
  retained and delegates with `productId = null`, so this is source- and binary-compatible.
- `LICENSE-COMMERCIAL.md` — draft terms for the commercial license the Noncommercial license
  points at. Tiers, term, scope and the redistribution/OEM case are written down; prices, support
  commitment and governing law are marked TBD and it has not had legal review.
- `docs/SELLING_THIS_LIBRARY.md` — the LemonSqueezy and Keygen dashboard setup needed to make the
  commercial license purchasable, and why the library deliberately does not gate itself.

### Changed
- **License: PolyForm Free Trial 1.0.0 to PolyForm Noncommercial 1.0.0.** Free Trial grants only
  32 days, and only for demonstration, testing and evaluation. That is the wrong basis for a
  library other projects depend on: `async-test-lib` is published under PolyForm Noncommercial
  and promises "free for non-commercial use", but pulls this library onto every consumer's
  runtime classpath, so its noncommercial users lost their license to the transitive dependency
  on day 33. Noncommercial has no time limit and matches the parent project, so the free tier is
  now coherent. Commercial use still requires a separate license, so nothing is given away.
  Applies from the next release; 0.2.0 and 0.2.1 remain published under Free Trial.
- JUnit 5.11.3 / 6.1.1 to 6.1.2 across the library, the consumer fixture and the examples.
- Gradle wrapper 8.13 to 9.6.1; `com.vanniktech.maven.publish` 0.30.0 to 0.37.0.
- CycloneDX Maven plugin 2.9.2 to 2.9.3; compiler plugin 3.13.0 to 3.15.0 and surefire 3.5.2
  to 3.5.6 in the consumer fixture and the example.
- pre-commit hooks: `pre-commit-java` v0.2.4 to v0.6.37, `gitleaks` v8.16.3 to v8.30.1,
  `pre-commit-hooks` v4.4.0 to v6.0.0.

### Fixed
- `CLAUDE.md` and `docs/architecture.md` described a testing approach the suite does not use.
  They claimed `mockMode(true)` and an injected `HttpClient`; both test classes actually drive a
  loopback `HttpServer` via `keygenBaseUri`. Neither of those two config options has any test
  coverage, which is now stated rather than implied.
- README install snippets pinned 0.1.0 while the project was at 0.2.1.
- `LicenseConfig.Builder#keygenProductId(...)` was accepted, stored and exposed via a getter, but
  never reached `KeygenValidator` — so validation was never scoped to a product and the README's
  "scope checks to this product" was false. A key issued for a different product of the same
  Keygen account validated successfully. It is now sent as `meta.scope.product`, covered by a
  wire-level test at both the validator and the `LicenseGate` level.

### Removed
- `.claude/common-license-lib.md`. It duplicated `CLAUDE.md`, was never loaded into context by
  any tool, and named the artifact `se.deversity.common:license-lib`, which does not exist. Its
  unique content moved into `docs/invariants.md` and `docs/common-tasks.md`.
- The `Copyright Notice:` example block under *Notices* in `LICENSE`. The `Copyright Notice:` line
  at the top of the file is the one that governs; the example restated it and was a place for a
  stale address to hide.

## [0.2.1] - 2026-04-19

Reconstructed from git history (tag `v0.2.1`); this release was published to Maven Central
without a changelog entry.

### Fixed
- Version conflicts between the library, the consumer fixture and `examples/minimal-gate`, which
  still referenced 0.1.0 after the 0.2.0 bump.
- Gradle build pinned to Java 21; Java 25 broke the build.
- `gradlew` was not executable, failing the GitHub Actions run.
- harden-runner egress policy blocked the Gradle distribution download.

## [0.2.0] - 2026-04-19

Reconstructed from git history (tag `v0.2.0`); this release was published to Maven Central
without a changelog entry.

### Added
- Maven Central publication via the Sonatype Central Portal: GPG signing, sources and javadoc
  jars, CycloneDX SBOM.
- StepSecurity hardening across the GitHub Actions workflows.
- `CLAUDE.md` and `docs/architecture.md` with PlantUML diagrams.

## [0.1.0] - 2026-04-19

### Added
- Initial release.
- `LicenseGate` primary entrypoint with email classification + Keygen online validation.
- `AllowListEmailClassifier` with a bundled list of ~45 common free-email providers.
  Consumer-supplied `additionalFreeProviders` / `additionalCommercialProviders` override or extend.
- `KeygenValidator` calling `POST /v1/accounts/{account}/licenses/actions/validate-key`,
  bound to the caller-supplied email via `meta.scope.email`.
- `LemonSqueezyCheckout.buildCheckoutUrl(...)` — signed, pre-filled checkout URLs.
- `LemonSqueezyWebhook.verifySignature(...)` — constant-time HMAC-SHA256 webhook signature
  verification.
- `LicenseConfig.Builder#allowOnNetworkError(boolean)` — opt-in fail-open on transient network errors.
- Dual build: Gradle (`build.gradle.kts`) + Maven (`pom.xml`), both publish to Maven Central Portal.
- Consumer-fixture Maven module exercising the public API end-to-end.
- `examples/minimal-gate` — 20-line demo.
