# Testing and CI

*The test suite, fuzzing, the `interop/` module, `apidiff`, and `jwttest`.*

## Test suite and fuzzing

The package is developed spec/TDD-first against `spec.md` §5. CI (`test`
job) runs `go build ./...` and `go test -race -covermode=atomic ...` on Go
1.27, and uploads coverage to Codecov.

A separate `fuzz` job runs three fuzz targets for 30s each on every push/PR:
`FuzzParse`, `FuzzDecryptClaims`, `FuzzParseKeySet` — exercising the
untrusted-input surfaces (arbitrary compact JWS/JWE strings, arbitrary JWKS
documents) for panics or unbounded allocation, per the "no panics on
malformed input" invariant in [[Design Decisions]].

## The `interop/` cross-check module

`interop/` is a **separate Go module** (its own `go.mod`) that cross-checks
every algorithm this library implements against `golang-jwt/jwt/v5` and
`go-jose/go-jose/v4`, in both directions: tokens this library signs must
verify under the reference libraries, and tokens the reference libraries
produce must verify under this library. Being a separate module keeps those
two third-party dependencies out of the dependency graph of anyone who
imports the main `github.com/NyeKo-ItL/jwt` package — the zero-runtime-
dependency guarantee applies to the importable module, not to its own test
tooling.

This module is what caught a real bug during development: the RFC 7518
§4.6.2 Concat KDF's `AlgorithmID` input for Key-Agreement-with-Key-Wrapping
(`ECDH-ES+A256KW`) must be the JWE header's `"alg"` value, not the wrap
algorithm's own name. A same-library round trip couldn't have surfaced
this, since both sides would have made the same mistake consistently — it
only showed up interoperating with an independent implementation. See
[[JWE Encryption]] for where this lives in the API.

## `jwttest`: conformance testing for your own implementations

The `jwttest` sub-package exports fakes and shared conformance suites so
consumers can validate a custom `KeyProvider` or `RevocationStore`
implementation without reimplementing the test logic themselves. It is meant
for test code and imports `testing`; it is not pulled into consumers that only
import the main `jwt` package. See the dedicated [[jwttest]] guide for exact
signatures and examples:

```go
jwttest.FakeKeyProvider
jwttest.FakeRevocationStore
jwttest.NewSigningPair(...)
jwttest.RunKeyProviderConformance(t, name, newProvider)
jwttest.RunRevocationStoreConformance(t, name, newStore)
```

Run one of these suites against a Redis-backed `KeyProvider` or a database-
backed `RevocationStore` and it exercises the same behavioral contract the
built-in implementations (`StaticKeyProvider`, `NewMemoryRevocationStore`,
...) are held to.

## `apidiff`: the semver gate

The `apidiff` CI job is a dormant-until-needed gate: it stays a no-op until
a `v[1-9]+.\d+.\d+` release tag exists (so it does nothing for `v0.x`, where
the API may still change between minor versions per the changelog). Once
such a tag exists, every push/PR is compared against the latest matching
release tag with `golang.org/x/exp/cmd/apidiff`, and the job:

- reports the *minimum* required version bump (patch / minor / major) in
  the job summary,
- and **fails only on an incompatible (major) change**, so an accidental
  breaking change can't land silently.

## Linting and vulnerability scanning

- `lint` — `golangci-lint`.
- `vuln` — `govulncheck` against the standard library and any dependency
  (in practice, none at runtime — see [[Design Decisions]]).

## Runnable examples

`examples/` holds five standalone `package main` programs, each
demonstrating one end-to-end capability without a test harness in the way.
See [[Examples]] for a walkthrough of each.

## See also

- **[[JWE Encryption]]** — the Concat KDF bug the `interop/` module caught.
- **[[Keys and JWKS]]** / **[[Opaque Tokens, Revocation and HTTP]]** — the
  `KeyProvider` / `RevocationStore` interfaces `jwttest` validates.
- **[[Design Decisions]]** — the invariants the test suite and fuzz targets
  exist to enforce.
