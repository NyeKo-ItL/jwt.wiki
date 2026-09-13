# Keys and JWKS

*The `Key` type, JWK/JWKS parsing, thumbprints, key resolution, and key-material parsers.*

## The `Key` type

`Key` is the package's JWK representation. Build one from a stdlib
`crypto.*` public key or an HMAC secret:

```go
jwt.FromRSAPublicKey(pub, kid ...string) Key
jwt.FromECDSAPublicKey(pub, kid ...string) Key
jwt.FromEd25519PublicKey(pub, kid ...string) Key
jwt.FromHMACSecret(secret, kid ...string) Key
```

`kid` is variadic (omit it, or pass exactly one) — consistent with every
other constructor in the package. `oct` (HMAC) keys deliberately refuse to
marshal into a servable JWKS document, since publishing a symmetric secret
in a JWKS endpoint would leak it.

`ParseKey(data []byte) (Key, error)` parses a single JWK from its JSON
form.

## JWK Sets

```go
jwt.NewKeySet(keys ...Key) *KeySet
jwt.ParseKeySet(data []byte) (*KeySet, error)
```

`*KeySet` implements `KeyProvider` directly, so a parsed JWKS document (from
a file, a request body, or a provider's published endpoint) can be handed
straight to `Parse`/`DecryptClaims`/`Middleware`.

## RFC 7638 thumbprints

```go
jwt.Thumbprint(k Key, hash ...crypto.Hash) (string, error)
jwt.ThumbprintBytes(kty KeyType, raw []byte, hash ...crypto.Hash) (string, error)
```

`hash` is variadic and defaults to SHA-256 when omitted, matching the `kid`
convention used throughout the package.

## `KeyProvider`: pluggable key resolution

`KeyProvider` is the interface `Parse` and `DecryptClaims` use to resolve a
verification/decryption key from a token's header (typically by `kid`). It
takes a `context.Context`, so a network-bound implementation can apply its
own timeout/cancellation — see [[Design Decisions]] for why every
storage-shaped concern in this library is an interface rather than a hard
dependency on an in-memory default.

Built-in implementations:

- `StaticKeyProvider(k Key) KeyProvider` — a single fixed key, ignores `kid`.
- `MapKeyProvider(byKID map[string]Key) KeyProvider` — an in-memory `kid`
  lookup table.
- `*KeySet` (above) — a parsed JWKS document.
- `*KeyFetcher` (below) — a live JWKS endpoint.

Implement `KeyProvider` yourself to back key resolution with Redis, a
database, or a secrets manager — nothing in `Parse`/`DecryptClaims`/
`Middleware` assumes a built-in implementation. The `jwttest` sub-package's
`RunKeyProviderConformance` suite (see [[Testing and CI]]) lets you validate
a custom implementation against the same behavioral contract the built-ins
satisfy.

## Fetching a live JWKS

```go
uri, _ := jwt.DiscoverJWKSURI(ctx, "https://accounts.google.com", nil)
keys := jwt.NewKeyFetcher(uri)
```

`DiscoverJWKSURI` reads `jwks_uri` from an OpenID Connect discovery document
(`<issuer>/.well-known/openid-configuration`). `NewKeyFetcher(uri, opts ...FetcherOption)`
returns a `KeyProvider` that fetches and caches the JWKS over HTTPS, is
size-capped, and respects `Cache-Control`. Options:
`WithHTTPClient(*http.Client)`, `WithMaxResponseBytes(int64)`,
`WithMinRefreshInterval(time.Duration)`.

`jku`/`x5u`/`jwk`/`x5c` header parameters are parsed and exposed for
inspection only — never automatically dereferenced or trusted to select a
verification key (RFC 8725 §3.9–3.10). Key resolution always goes through
the `KeyProvider` you supplied, not through anything embedded in the token
itself.

## Key-material parsers

Explicit per-encoding, no format auto-detection:

```go
jwt.ParsePKCS8PrivateKey(der []byte) (crypto.Signer, error)
jwt.ParsePKCS1PrivateKey(der []byte) (*rsa.PrivateKey, error)
jwt.ParseSEC1ECPrivateKey(der []byte) (*ecdsa.PrivateKey, error)
jwt.ParsePKIXPublicKey(der []byte) (crypto.PublicKey, error)
jwt.ParseEd25519PrivateKeySeed(seed []byte) (ed25519.PrivateKey, error)
jwt.ParseEd25519PrivateKeyExpanded(raw []byte) (ed25519.PrivateKey, error)
jwt.ParseEd25519PublicKey(raw []byte) (ed25519.PublicKey, error)
jwt.ParseOpenSSHPrivateKey(raw []byte) (crypto.Signer, error) // unencrypted only
```

The library never reads a file or generates key material itself — every
parser takes `[]byte` the caller already produced (e.g. via `pem.Decode`),
and the caller picks the parser matching the known encoding rather than the
library guessing across PEM/hex/base64/raw.

## See also

- **[[JWS Signing and Verification]]** / **[[JWE Encryption]]** — where
  `Key` and `KeyProvider` feed into signing, verification, and decryption.
- **[[Design Decisions]]** — why key resolution is an injectable interface
  and why the library never touches the filesystem.
- **[[Testing and CI]]** — `jwttest.RunKeyProviderConformance` for testing a
  custom `KeyProvider`.
