# Claims and OIDC

*`RegisteredClaims`, the JOSE header, and the OIDC / provider claim sets.*

## `RegisteredClaims`

Embed `jwt.RegisteredClaims` in your own struct to flatten the full RFC
7519 §4.1 registered claim set (`iss`, `sub`, `aud`, `exp`, `nbf`, `iat`,
`jti`) into it — there is no separate wrapper/generic `Claims[T]` type; the
struct you define *is* the claims type, and `Sign`/`Parse`/`DecryptClaims`/
`ClaimsFromContext` are generic over it directly:

```go
type MyClaims struct {
    jwt.RegisteredClaims
    Role string `json:"role,omitempty"`
}
```

Supporting types: `Audience` (a `[]string` that marshals as a bare string
when it has exactly one element, per RFC 7519 §4.1.3), `NumericDate` /
`NewNumericDate(t time.Time) *NumericDate` (RFC 7519 §2's `NumericDate`),
and `Confirmation` (RFC 7800 `cnf`, for proof-of-possession tokens).

## The JOSE header

`Header` models the full RFC 7515 §4.1 JOSE header — `alg`, `kid`, `typ`,
`cty`, and the rest — exposed for inspection after `Parse`/`ParseInsecure`,
including the deliberately-never-dereferenced `jku`/`x5u`/`jwk`/`x5c`
fields (see [[Keys and JWKS]]).

## OpenID Connect claims

`StandardClaims` models the OIDC standard claims (`email`,
`email_verified`, `name`, `picture`, ...), plus `Address` for the OIDC
address claim object.

Provider-specific extension claims ship as ready-made types, since OIDC
interoperability with real identity providers is a first-class concern (see
[[Design Decisions]]):

| Provider | Claims type | Ready-made ID-token type |
|---|---|---|
| Google | `GoogleClaims` | `GoogleIDToken` |
| Okta | `OktaClaims` | `OktaIDToken` |
| Microsoft Entra ID | `EntraClaims` | `EntraIDToken` |

Each `*IDToken` type embeds `RegisteredClaims` + `StandardClaims` + the
provider's own claims, ready to pass directly as the `dst` of `Parse`:

```go
var idt jwt.GoogleIDToken
err := jwt.Parse(ctx, raw, &idt, keys,
    jwt.WithAllowedAlgorithms(jwt.RS256),
    jwt.WithAudience(clientID),
)
```

See `examples/verify_idtoken` (walked through in [[Examples]]) for a full
worked example against a provider's JWKS document.

## RFC 9068 access tokens

```go
type AccessTokenClaims struct { ... }
const AccessTokenType = "at+jwt"
func ValidateAccessTokenClaims(claims AccessTokenClaims) error
```

`AccessTokenClaims` models the RFC 9068 OAuth 2.0 JWT access-token profile.
Emit the required `"typ": "at+jwt"` header when signing with
`jwt.Sign(claims, signer, jwt.WithType(jwt.AccessTokenType))`, and validate
the profile-specific claim requirements (beyond what `Parse`'s standard
options already check) with `ValidateAccessTokenClaims`.

## See also

- **[[JWS Signing and Verification]]** — `Sign` and `Parse`, which these
  claim types are generic arguments to.
- **[[Keys and JWKS]]** — resolving the keys a provider's JWKS document
  publishes.
- **[[Examples]]** — `verify_idtoken` walks the full flow end to end.
- **[[Design Decisions]]** — why OIDC provider interoperability is a
  first-class concern.
