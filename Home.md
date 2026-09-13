# jwt

[![Go Reference](https://pkg.go.dev/badge/github.com/NyeKo-ItL/jwt.svg)](https://pkg.go.dev/github.com/NyeKo-ItL/jwt)
[![CI](https://github.com/NyeKo-ItL/jwt/actions/workflows/ci.yml/badge.svg)](https://github.com/NyeKo-ItL/jwt/actions/workflows/ci.yml)
[![Scheduled fuzzing](https://github.com/NyeKo-ItL/jwt/actions/workflows/fuzz.yml/badge.svg)](https://github.com/NyeKo-ItL/jwt/actions/workflows/fuzz.yml)
[![Release](https://github.com/NyeKo-ItL/jwt/actions/workflows/release.yml/badge.svg)](https://github.com/NyeKo-ItL/jwt/actions/workflows/release.yml)
[![Latest release](https://img.shields.io/github/v/release/NyeKo-ItL/jwt?display_name=tag&sort=semver)](https://github.com/NyeKo-ItL/jwt/releases/latest)
[![codecov](https://codecov.io/gh/NyeKo-ItL/jwt/graph/badge.svg?token=9IQF77HVZA)](https://codecov.io/gh/NyeKo-ItL/jwt)
[![CodeQL](https://github.com/NyeKo-ItL/jwt/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/NyeKo-ItL/jwt/actions/workflows/github-code-scanning/codeql)
[![Security scans](https://github.com/NyeKo-ItL/jwt/actions/workflows/security.yml/badge.svg)](https://github.com/NyeKo-ItL/jwt/actions/workflows/security.yml)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/NyeKo-ItL/jwt/badge)](https://securityscorecards.dev/viewer/?uri=github.com/NyeKo-ItL/jwt)
[![Dependabot Updates](https://github.com/NyeKo-ItL/jwt/actions/workflows/dependabot/dependabot-updates/badge.svg)](https://github.com/NyeKo-ItL/jwt/actions/workflows/dependabot/dependabot-updates)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A single-package JWT / JOSE library for Go: JWS signing and verification, JWE
encryption, JWK / JWKS handling with pluggable key resolution, OIDC and
provider-specific claim sets, the RFC 9068 access-token profile, opaque-token
utilities, revocation, and a thin RFC 6750 bearer adapter — one import path,
zero third-party runtime dependencies.

## Quick start

```sh
go get github.com/NyeKo-ItL/jwt
```

```go
signer, _ := jwt.NewHMACSigner(jwt.HS256, secret, "k1")
token, _ := jwt.Sign(MyClaims{
    RegisteredClaims: jwt.RegisteredClaims{
        Issuer:    "me",
        ExpiresAt: jwt.NewNumericDate(time.Now().Add(time.Hour)),
    },
}, signer)

keys := jwt.StaticKeyProvider(jwt.FromHMACSecret(secret, "k1"))
var claims MyClaims // type inferred from &claims — no jwt.Parse[...]
err := jwt.Parse(ctx, token, &claims, keys, jwt.WithAllowedAlgorithms(jwt.HS256))
```

`jwt.WithAllowedAlgorithms` is mandatory (RFC 8725 §3.1); `alg: none` is
never representable in either direction. See **[[JWS Signing and
Verification]]** for the full API, or **[[Examples]]** for five complete,
runnable programs.

## What it covers

`jwt` covers JWS (HMAC, RSA-PSS sign / PKCS#1 v1.5 verify, ECDSA, Ed25519),
JWE (RSA-OAEP-256, ECDH-ES(+A256KW), A256KW, `dir` with AES-GCM), the full
RFC 7519 claim model, the full RFC 7515 JOSE header, JWK/JWKS with pluggable
key resolution (`KeyProvider`, `KeySet`, `KeyFetcher`), RFC 7638 thumbprints,
OIDC standard and provider claim sets, opaque-token utilities, revocation
(`RevocationStore`), per-encoding key-material parsers, and a bearer
extraction/middleware adapter. Verification is mandatory-allowlist by
construction: `Parse` and every `Decrypter` reject any algorithm the caller
did not explicitly permit.

The authoritative design document is [`spec.md`](https://github.com/NyeKo-ItL/jwt/blob/main/spec.md)
in the repository root; this wiki is a guided tour of the same material,
organized around how you'd actually reach for the library.

## Guide index

**Why the API looks the way it does**

- **[[Design Decisions]]** — the binding constraints: why one package, why
  signing is curated but verifying is permissive, why `alg: none` cannot exist, why
  every storage-shaped dependency is an interface, and the security
  invariants enforced by the library itself.

**Using the library, by concern**

- **[[JWS Signing and Verification]]** — `Sign` / `Parse` / `ParseInsecure`,
  the algorithm allowlist, `Signer` / `Verifier`, and the built-in
  constructors for HMAC, RSA-PSS, RSA PKCS#1 v1.5 (verify-only), ECDSA and
  Ed25519.
- **[[JWE Encryption]]** — `EncryptClaims` / `DecryptClaims`, key management
  (`RSA-OAEP-256`, `ECDH-ES(+A256KW)`, `A256KW`, `dir`), and why decryption
  fails closed with one generic error.
- **[[Keys and JWKS]]** — the `Key` type, JWK/JWKS parsing and serving,
  RFC 7638 thumbprints, `KeyProvider` implementations, `KeyFetcher` /
  `DiscoverJWKSURI`, and the dependency-free key-material parsers.
- **[[Claims and OIDC]]** — `RegisteredClaims`, `StandardClaims`, the
  Google/Okta/Entra ID claim sets and ready-made ID-token types, and the
  RFC 9068 access-token profile.
- **[[Opaque Tokens, Revocation and HTTP]]** — `OpaqueToken`, refresh-token
  rotation with reuse detection (`TokenFamily` / `RotationResult`),
  `RevocationStore`, and the RFC 6750 bearer helpers (`BearerToken`,
  `Middleware`, `WriteChallenge`).

**Seeing it run**

- **[[Examples]]** — a walkthrough of the five runnable programs under
  `examples/`.
- **[[Testing and CI]]** — how the test suite, fuzz targets, the `interop/`
  cross-check module, and the `apidiff` semver gate fit together, and the
  `jwttest` sub-package for testing your own `KeyProvider` /
  `RevocationStore` implementations.

## Scope

**In:** JWS, JWE, JWK/JWKS, RFC 7638 thumbprints, RFC 9068 access-token
claims, opaque tokens, refresh-rotation shapes, revocation, RFC 6750 bearer
extraction.

**Out:** an OAuth 2.x authorization server, OIDC relying-party flow
orchestration, file I/O, key generation. See `spec.md` §2.2 for the full
rationale.

## Project links

[README](https://github.com/NyeKo-ItL/jwt#readme) ·
[CHANGELOG](https://github.com/NyeKo-ItL/jwt/blob/main/CHANGELOG.md) ·
[CONTRIBUTING](https://github.com/NyeKo-ItL/jwt/blob/main/CONTRIBUTING.md) ·
[SECURITY](https://github.com/NyeKo-ItL/jwt/blob/main/SECURITY.md) ·
[spec.md](https://github.com/NyeKo-ItL/jwt/blob/main/spec.md) ·
[pkg.go.dev](https://pkg.go.dev/github.com/NyeKo-ItL/jwt)
