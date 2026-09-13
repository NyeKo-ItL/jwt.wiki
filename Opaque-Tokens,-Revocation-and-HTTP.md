# Opaque Tokens, Revocation and HTTP

*`OpaqueToken`, refresh-token rotation, `RevocationStore`, and the RFC 6750 bearer adapter.*

## Opaque tokens

`OpaqueToken` models a non-JWT bearer token (e.g. a refresh token) as a
random string plus its stored hash. There are exactly two constructors,
deliberately — see [[Design Decisions]]:

```go
jwt.NewOpaqueToken() (OpaqueToken, error)       // fresh random token
jwt.DeriveOpaqueToken(raw string) OpaqueToken   // deterministic, from a caller-held string
```

Comparison and hashing helpers use constant-time comparison throughout,
never `==`/`bytes.Equal`:

```go
jwt.Hash(raw string) string
jwt.Equal(storedHash, raw string) bool // crypto/subtle-backed
```

Only ever persist `OpaqueToken.Hash` — never the raw token — the same way
you would a password hash.

## Refresh-token rotation with reuse detection

The library supplies the *shapes*; rotation policy and storage are the
application's:

```go
jwt.NewTokenFamily() TokenFamily
type RotationResult struct{ Next OpaqueToken; ReuseDetected bool }
```

A `TokenFamily` groups the chain of tokens issued from one original login;
each rotation call checks the presented token against the single live
token for that family. Presenting anything else — a superseded or forged
token — is reuse: the whole family should be revoked, since it indicates
the previous token was exfiltrated. See `examples/refresh_rotation` (walked
through in [[Examples]]) for a complete reference rotator implementation.

## Revocation

```go
type RevocationStore interface {
    IsRevoked(ctx context.Context, id string) (bool, error)
    Revoke(ctx context.Context, id string, reason RevocationReason, until time.Time) error
}
jwt.NewMemoryRevocationStore() RevocationStore
```

`RevocationReason` is an open string type with named constants (e.g.
`jwt.ReasonLogout`, `jwt.ReasonReuseDetected`). Like `KeyProvider`,
`RevocationStore` is an injectable interface — the in-memory implementation
is a convenience default, not something call sites depend on. Back it with
Redis or a database in production; validate a custom implementation with
`jwttest.RunRevocationStoreConformance` (see [[Testing and CI]]).

## RFC 6750 bearer helpers

```go
jwt.BearerToken(r *http.Request) (string, bool)
jwt.Middleware(keys KeyProvider, opts ...ParseOption) func(http.Handler) http.Handler
jwt.ClaimsFromContext[C any](ctx context.Context, dst *C) error
jwt.WriteChallenge(w http.ResponseWriter, realm string, err error)
```

`Middleware` extracts the bearer token, runs it through `Parse` with the
given `KeyProvider` and `ParseOption`s, and stores the verified claims in
the request context on success; on failure it writes the RFC 6750
`WWW-Authenticate` challenge itself via `WriteChallenge`. Handlers retrieve
the verified claims with `ClaimsFromContext`, which mirrors `Parse`'s
generic dst-pointer shape:

```go
protected := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    var claims apiClaims
    if err := jwt.ClaimsFromContext(r.Context(), &claims); err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    fmt.Fprintf(w, "hello %s\n", claims.Subject)
})
handler := jwt.Middleware(keys, jwt.WithAllowedAlgorithms(jwt.HS256))(protected)
```

`Middleware` itself is not generic — the claims type is only fixed at the
`ClaimsFromContext` call inside the wrapped handler, so one `Middleware`
instance can front handlers with different claims shapes.

This is deliberately a thin adapter, not an authorization framework: it
covers extraction, verification, and the standard challenge response — role
or scope checks, rate limiting, and everything else stay the application's
responsibility.

## See also

- **[[JWS Signing and Verification]]** — `Parse`, which `Middleware` wraps.
- **[[Design Decisions]]** — why `OpaqueToken` has exactly two constructors
  and why `RevocationStore` is an injectable interface.
- **[[Testing and CI]]** — `jwttest.RunRevocationStoreConformance` for
  testing a custom `RevocationStore`.
- **[[Examples]]** — `refresh_rotation` and `http_middleware` walk both
  halves of this page end to end.
