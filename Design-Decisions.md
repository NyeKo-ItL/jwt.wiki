# Design Decisions

_The binding constraints, not suggestions, that shape every part of the API._

These are the binding constraints from `spec.md` §0 and §4 that shape every
part of the API. They are constraints the library
enforces on itself, not suggestions a caller can opt out of.

## One package, not many

Every concern — JWS, JWE, JWK/JWKS, OIDC provider claims, the RFC 9068
access-token profile, opaque tokens, revocation, the HTTP bearer adapter,
key-material parsing — lives in the single `jwt` package, organized
internally into cohesive files, not sub-packages. This mirrors how large
standard-library packages stay single-package despite covering many concerns
(`encoding/json` spans encode/decode/scan/stream/tags; `crypto/tls` spans the
handshake, cipher suites, and session cache) rather than forcing every
caller to juggle a dozen import paths for one coherent concept. Splitting
into sub-packages this early is exactly the kind of premature structure that
makes a small library tedious to write against.

## Signing is curated; verifying is permissive; both stay open to extension

For every key type, the library only _ships_ a built-in `Signer` constructor
for the best-practice algorithm(s) of that family. `Verifier` construction,
by contrast, covers the entire applicable JWA/EdDSA registry, because the
library must validate tokens minted by third parties (Google, Okta,
Microsoft Entra ID, any other conformant issuer) that may use an algorithm
the library would never choose itself:

| Key family | Built-in signing                 | Built-in verification                                          |
| ---------- | -------------------------------- | -------------------------------------------------------------- |
| HMAC       | HS256 / HS384 / HS512            | same three                                                     |
| RSA        | **PS256/384/512 (RSA-PSS) only** | PS256/384/512 **and** RS256/384/512 (PKCS#1 v1.5, verify-only) |
| ECDSA      | ES256 / ES384 / ES512            | same three                                                     |
| EdDSA      | Ed25519                          | Ed25519                                                        |

Google, Okta, and Entra ID all issue RS256 ID tokens today, so verification
must support PKCS#1 v1.5 — but the library will never _produce_ a PKCS#1
v1.5 signature out of the box; RSA-PSS is the only RSA signing path it
ships.

Crucially, **"curated" describes the built-in constructors, not a closed
type system.** `Signer` and `Verifier` are plain interfaces. Nothing stops a
caller from implementing `Signer` for RS256 themselves, or for an HSM/KMS-
backed key, or for an algorithm this library has never heard of —
`jwt.Sign` takes a `Signer`, full stop, with no internal type-switch over a
closed set of "known" signers. `Algorithm` is an open `string` type, not a
sealed enum, specifically so a caller-defined algorithm identifier works
exactly like a built-in one.

**`alg: none` (RFC 7518 §3.6) is the one deliberate exception:** it is never
representable, in either direction, under any circumstance. This is not
something a custom `Signer`/`Verifier` can route around, since `Parse`'s
mandatory allowlist is checked independently of whatever the resolved key
claims to support.

## RFC compliance is a single mandatory bar, not a tiered wishlist

JWT, JWS, JWA, EdDSA-in-JOSE, JWK, JWK Thumbprint, the JWT BCP, Bearer Token
Usage, JWE, the OAuth 2.0 JWT access-token profile, and PoP confirmation
claims are all in scope for the same release, not staged behind a "v2
someday."

## Every RFC-registered generic JWT claim is modeled

`RegisteredClaims` covers the full RFC 7519 §4.1 set; embed it in your own
struct rather than reaching for a separate wrapper type.

## OIDC provider interoperability is first-class

The standard OpenID Connect claims plus the specific extension claims used
by Google, Okta, and Microsoft Entra ID ship as ready-made types
(`GoogleClaims`/`GoogleIDToken`, `OktaClaims`/`OktaIDToken`,
`EntraClaims`/`EntraIDToken`) — not left as an exercise for every consumer
to redefine.

## Every storage-shaped concern is an injectable interface

This applies to JWKS key resolution (`KeyProvider`) and to revocation state
(`RevocationStore`). The library ships an in-memory default for each
(`StaticKeyProvider`/`MapKeyProvider`/`KeySet`/`KeyFetcher`,
`NewMemoryRevocationStore`), but nothing in the API depends on that default
— a Redis-, database-, or remote-JWKS-backed implementation drops in without
touching call sites. Both interfaces take a `context.Context` so a
network-bound implementation can apply its own timeouts and cancellation.

## The library never touches the filesystem and never invents key material

No file loading, no file-permission checks, no ephemeral/dev key
generation. Every function that needs key material takes `[]byte` or a
stdlib `crypto.*` type that the caller already produced. Format parsing is
explicit per encoding (PKCS#8, PKCS#1, SEC1, PKIX, raw Ed25519 seed /
expanded / public, unencrypted OpenSSH) — no auto-detection or guessing
across PEM, hex, base64, or raw.

## Opaque tokens have exactly two constructors

`NewOpaqueToken` generates a fresh random token; `DeriveOpaqueToken`
deterministically derives a token-shaped value from a string the caller
already holds. Nothing in between, and no third mode.

## API surface follows established Go conventions

Generics carry the caller's claims type through `Sign`/`Parse`/
`DecryptClaims`/`ClaimsFromContext` via a `dst *C` pointer argument, so the
type is inferred from the call site — no `jwt.Parse[MyClaims](...)` explicit
instantiation needed. Options are a small closed set of interfaces
(`ParseOption`, `SignOption`) satisfied both by functional `With*`
constructors and by a reusable `ParseOptions{}` / `SignOptions{}` struct, so
a shared baseline and a per-call override combine in one call instead of
forcing a choice between "functional options" and "config struct."

## Security requirements enforced by the library itself (spec §4)

These are non-negotiable and are enforced internally, not left to caller
discipline:

1. **Mandatory algorithm allowlist on every `Parse`/`Decrypt` call.** There
   is no "accept whatever the header says" mode, whether the `Signer`/
   `Verifier` involved is built-in or caller-supplied.
2. **`alg: none` and JWE `"enc": none`-equivalent constructions are
   unrepresentable.** No built-in implementation exists for them, and the
   allowlist check runs independently of what a custom implementation
   reports.
3. Built-in _signing_ is restricted to the curated best-practice set per key
   type; built-in _verification_ is not; both remain open to caller
   extension.
4. **Verified vs. unverified parsing are distinct, differently-named
   functions** (`Parse`/`DecryptClaims` vs `ParseInsecure`). The insecure
   path's result must never be used for an authorization decision — only
   read-only inspection (e.g. looking up a session by an expired token's
   `jti`).
5. **Constant-time comparisons** for every secret/hash comparison (HMAC
   verification, opaque-token hash comparison), via `crypto/hmac.Equal` /
   `crypto/subtle.ConstantTimeCompare` — never `==` or `bytes.Equal`.
6. **Minimum key-size enforcement**: HMAC keys shorter than the hash's
   output size are rejected at construction time; RSA keys below 2048 bits
   are rejected, for both JWS and JWE. This applies to every built-in
   constructor — by construction it's not something a custom `Signer`/
   `Verifier` inherits, the same way Go trusts any interface implementation.
7. **JWE decryption fails closed**: the AEAD tag is verified before any
   plaintext is returned; on failure the library returns one generic error,
   never partial or unauthenticated plaintext.
8. **`jku`, `x5u`, `jwk`, `x5c` header parameters are never automatically
   dereferenced or trusted to select a verification key.** They're parsed
   and exposed for inspection only (RFC 8725 §3.9–3.10).
9. **`KeyProvider` and `RevocationStore` lookups both take a
   `context.Context`.**
10. **Anti-confusion check at resolution time**: when `Parse` resolves a
    `Key` via `KeyProvider.Lookup`, it verifies the `Key`'s own type/
    algorithm family matches the token header's `alg` before building a
    `Verifier` from it — an RSA `Key` can never satisfy an `HS256` header.
11. **No panics on malformed input.** Every public parsing/decryption
    function returns `error`; malformed, truncated, or oversized tokens must
    not panic or allocate unbounded memory.
12. **Clock is injectable** (`WithClock`) for every time-based check.

## See also

- **[[JWS Signing and Verification]]** — the allowlist, `Signer`/`Verifier`,
  and the anti-confusion check in the concrete API.
- **[[JWE Encryption]]** — the fail-closed decryption invariant in practice.
- **[[Keys and JWKS]]** / **[[Opaque Tokens, Revocation and HTTP]]** — the
  injectable `KeyProvider` / `RevocationStore` interfaces.
- **[[Home]]** — full guide index.
