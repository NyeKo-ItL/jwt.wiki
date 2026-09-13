# JWS Signing and Verification

*`Sign`, `Parse`, and the built-in `Signer` / `Verifier` constructors.*

## Sign

```go
type MyClaims struct {
    jwt.RegisteredClaims
    Role string `json:"role,omitempty"`
}

signer, _ := jwt.NewEd25519Signer(priv) // kid is optional (variadic)
token, _ := jwt.Sign(MyClaims{
    RegisteredClaims: jwt.RegisteredClaims{
        Issuer:    "me",
        ExpiresAt: jwt.NewNumericDate(time.Now().Add(time.Hour)),
    },
    Role: "admin",
}, signer)
```

`Sign[C any](claims C, signer Signer, opts ...SignOption) (string, error)` —
the claims type `C` is any struct that marshals to a JSON object; embed
`jwt.RegisteredClaims` to flatten `iss`/`sub`/`exp`/... into it.

`SignOption` values: `WithType(typ string)` (sets `typ`; use
`jwt.WithType(jwt.AccessTokenType)` to emit `"typ": "at+jwt"` per RFC 9068)
and `WithContentType(cty string)`. They combine with a reusable
`SignOptions{}` struct the same way `ParseOption` does — see below.

## Parse

```go
keys := jwt.StaticKeyProvider(jwt.FromEd25519PublicKey(pub))
var claims MyClaims // type is inferred from &claims — no jwt.Parse[...]
err := jwt.Parse(ctx, token, &claims, keys,
    jwt.WithAllowedAlgorithms(jwt.EdDSA),
    jwt.WithIssuer("me"),
)
```

`Parse[C any](ctx context.Context, token string, dst *C, keys KeyProvider, opts ...ParseOption) error`.
`jwt.WithAllowedAlgorithms` is **mandatory** (RFC 8725 §3.1) — there is no
"accept whatever the header says" mode. `alg: none` is never representable
in either direction, regardless of allowlist contents.

Other `ParseOption`s: `WithAudience(aud string)`, `WithIssuer(iss string)`,
`WithClock(now func() time.Time)`, `WithLeeway(d time.Duration)`,
`WithRequiredClaims(names ...string)`, `WithRequiredType(typ string)`.

### Reusable options

`ParseOption` and `SignOption` are interfaces satisfied both by the
functional `With*` constructors and by a plain struct
(`ParseOptions{}`/`SignOptions{}`), so a shared baseline combines with a
per-call override in the same call, left to right, later wins:

```go
var apiOpts = jwt.ParseOptions{
    AllowedAlgorithms: []jwt.Algorithm{jwt.EdDSA},
    Issuer:            "me",
}
err := jwt.Parse(ctx, token, &claims, keys, apiOpts, jwt.WithAudience("orders"))
```

### Unverified parsing

`ParseInsecure[C any](token string, dst *C) error` decodes claims **without**
verifying the signature. Its result must never be used for an authorization
decision — only for read-only inspection, e.g. looking up a session by an
expired token's `jti`. It is intentionally a separate, differently-named
function from `Parse` rather than a flag, so misuse is a visible call-site
choice, not a forgettable option.

## Built-in `Signer` / `Verifier` constructors

| Family | Signing | Verification |
|---|---|---|
| HMAC | `NewHMACSigner(alg, key, kid...)` — HS256/384/512 | `NewHMACVerifier(alg, key, kid...)` — same three |
| RSA | `NewRSAPSSSigner(alg, key, kid...)` — PS256/384/512 only | `NewRSAPSSVerifier` (PS256/384/512) and `NewRSAPKCS1Verifier` (RS256/384/512, verify-only) |
| ECDSA | `NewECDSASigner(alg, key, kid...)` — ES256/384/512 | `NewECDSAVerifier` — same three |
| EdDSA | `NewEd25519Signer(key, kid...)` | `NewEd25519Verifier(key, kid...)` |

`kid` is variadic everywhere (`kid ...string`) — omit it, or pass exactly
one. HMAC keys shorter than the hash's output size, and RSA keys below 2048
bits, are rejected at construction time.

`Signer` and `Verifier` are plain interfaces — see [[Design Decisions]] for
why signing is curated to best-practice algorithms per family while
verification deliberately covers the full JWA/EdDSA registry (needed to
validate third-party tokens from Google/Okta/Entra ID), and how a caller
implements either interface for an algorithm or an HSM/KMS-backed key the
library doesn't ship.

## Anti-confusion check

When `Parse` resolves a `Key` via `KeyProvider.Lookup`, it checks that the
key's own type/algorithm family matches the token header's `alg` *before*
building a `Verifier` from it. An RSA `Key` can never be used to satisfy an
`HS256` header, regardless of what the token claims.

## HTTP integration

See [[Opaque Tokens, Revocation and HTTP]] for `Middleware`, `BearerToken`,
`ClaimsFromContext`, and `WriteChallenge`, which wrap `Parse` for RFC 6750
bearer-token handlers.

## See also

- **[[Design Decisions]]** — why signing is curated but verifying is
  permissive, and why `alg: none` is unrepresentable.
- **[[Keys and JWKS]]** — `KeyProvider` and the `Key` type used to resolve
  verification keys.
- **[[Claims and OIDC]]** — the ready-made claim types typically passed as
  `Parse`'s `dst`.
- **[[Examples]]** — `basic_hmac` and `verify_idtoken` walk this end to end.
