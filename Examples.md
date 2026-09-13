# Examples

*Five runnable programs, one per core capability.*

Five runnable programs live under `examples/` in the repository, each a
self-contained `package main` demonstrating one capability end to end. Run
any of them with `go run ./examples/<name>`.

## `basic_hmac` — sign and verify with HS256

The minimal round trip: generate a 32-byte secret, sign a claims struct that
embeds `RegisteredClaims`, then verify it back with a matching
`StaticKeyProvider`.

```go
signer, _ := jwt.NewHMACSigner(jwt.HS256, secret, "sess-key-1")
token, _ := jwt.Sign(sessionClaims{
    RegisteredClaims: jwt.RegisteredClaims{
        Issuer: "https://auth.example", Subject: "user-42",
        Audience: jwt.Audience{"https://api.example"},
        ExpiresAt: jwt.NewNumericDate(time.Now().Add(15 * time.Minute)),
    },
    Role: "admin",
}, signer)

keys := jwt.StaticKeyProvider(jwt.FromHMACSecret(secret, "sess-key-1"))
var claims sessionClaims
err := jwt.Parse(context.Background(), token, &claims, keys,
    jwt.WithAllowedAlgorithms(jwt.HS256),
    jwt.WithIssuer("https://auth.example"),
    jwt.WithAudience("https://api.example"),
)
```

Full source: `examples/basic_hmac/main.go`.

## `http_middleware` — protect a handler with `jwt.Middleware`

Wraps an `http.Handler` with `jwt.Middleware`, then drives it with two
in-process requests via `httptest`: one with a valid bearer token (handler
reads verified claims with `ClaimsFromContext`), one with no
`Authorization` header at all (middleware writes the RFC 6750
`WWW-Authenticate` challenge itself).

```go
handler := jwt.Middleware(keys,
    jwt.WithAllowedAlgorithms(jwt.HS256),
    jwt.WithAudience("https://api.example"),
)(protected)
```

Full source: `examples/http_middleware/main.go`. See [[Opaque Tokens, Revocation and HTTP]].

## `jwe_roundtrip` — encrypt and decrypt claims as a JWE

Generates an ephemeral P-256 key, encrypts a claims struct with
`ECDH-ES+A256KW` / `A256GCM`, then decrypts it back — and notes that any
failure surfaces as a single generic error, since JWE decryption fails
closed:

```go
enc, _ := jwt.NewECDHESEncrypter(&recipient.PublicKey, jwt.ECDHESA256KW, jwt.A256GCM, "kid-1")
compact, _ := jwt.EncryptClaims(payload{...}, enc)

dec, _ := jwt.NewECDHESDecrypter(recipient, "kid-1")
var claims payload
err := jwt.DecryptClaims(context.Background(), compact, &claims, dec,
    jwt.WithIssuer("https://issuer.example"),
)
```

Full source: `examples/jwe_roundtrip/main.go`. See [[JWE Encryption]].

## `refresh_rotation` — opaque refresh tokens with reuse detection

A worked reference implementation of a `rotator` that keeps, per
`TokenFamily`, the hash of the single live token. It demonstrates the
intended usage of `OpaqueToken`, `TokenFamily`, `RotationResult`, and
`RevocationStore` together: rotating forward is fine, but replaying a
superseded token revokes the entire family — even the token that *was*
still live is rejected afterward.

```go
res, _ := r.rotate(ctx, fam, t1.Raw)      // t1 -> t2, fine
res, _  = r.rotate(ctx, fam, t1.Raw)      // replay of superseded t1: family revoked
res, _  = r.rotate(ctx, fam, t2.Raw)      // even t2 (the live token) now rejected
```

Full source: `examples/refresh_rotation/main.go`. See [[Opaque Tokens, Revocation and HTTP]].

## `verify_idtoken` — verify a provider ID token over a JWKS document

Signs a `jwt.GoogleIDToken` with ES256, publishes the public key as a JWKS
document (`jwt.NewKeySet` + JSON marshal — standing in for a provider's
published endpoint), then verifies it as a relying party would, entirely
offline. Swap `jwt.ParseKeySet` for `jwt.NewKeyFetcher(uri)` to hit a real
provider's live JWKS endpoint instead.

```go
jwks, _ := json.Marshal(jwt.NewKeySet(jwt.FromECDSAPublicKey(&priv.PublicKey, kid)))
keys, _ := jwt.ParseKeySet(jwks)

var claims jwt.GoogleIDToken
err := jwt.Parse(context.Background(), idToken, &claims, keys,
    jwt.WithAllowedAlgorithms(jwt.ES256, jwt.RS256), // Google normally uses RS256
    jwt.WithIssuer("https://accounts.google.com"),
    jwt.WithAudience("1234567890.apps.googleusercontent.com"),
)
```

Full source: `examples/verify_idtoken/main.go`. See [[Keys and JWKS]] and
[[Claims and OIDC]].

## See also

- **[[JWS Signing and Verification]]**, **[[JWE Encryption]]**,
  **[[Keys and JWKS]]**, **[[Claims and OIDC]]**,
  **[[Opaque Tokens, Revocation and HTTP]]** — the concept guide behind each
  example.
- **[[Testing and CI]]** — how the examples fit alongside the test suite,
  fuzzing, and the `interop/` module.
