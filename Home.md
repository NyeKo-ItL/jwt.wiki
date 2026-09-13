# jwt

A single-package JWT / JOSE library for Go: JWS signing and verification, JWE
encryption, JWK / JWKS handling with pluggable key resolution, OIDC and
provider-specific claim sets, the RFC 9068 access-token profile, opaque-token
utilities, revocation, and a thin RFC 6750 bearer adapter — one import path,
zero third-party runtime dependencies.

```sh
go get github.com/NyeKo-ItL/jwt
```

`jwt` covers JWS (HMAC, RSA-PSS sign / PKCS#1 v1.5 verify, ECDSA, Ed25519),
JWE (RSA-OAEP-256, ECDH-ES(+A256KW), A256KW, `dir` with AES-GCM), the full
RFC 7519 claim model, the full RFC 7515 JOSE header, JWK/JWKS with pluggable
key resolution (`KeyProvider`, `KeySet`, `KeyFetcher`), RFC 7638 thumbprints,
OIDC standard and provider claim sets, opaque-token utilities, revocation
(`RevocationStore`), per-encoding key-material parsers, and a bearer
extraction/middleware adapter. Verification is mandatory-allowlist by
construction: `Parse` and every `Decrypter` reject any algorithm the caller
did not explicitly permit, and `alg: none` is never representable in either
direction.

The authoritative design document is [`spec.md`](https://github.com/NyeKo-ItL/jwt/blob/main/spec.md)
in the repository root; this wiki is a guided tour of the same material,
organized around how you'd actually reach for the library.

## Pages

- **[[Design Decisions]]** — the "partis pris": why one package, why signing
  is curated but verifying is permissive, why `alg: none` cannot exist, why
  every storage-shaped dependency is an interface, and the other constraints
  that shape the whole API.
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
