# JWE Encryption

*`EncryptClaims` / `DecryptClaims`, key management, and content encryption.*

## Encrypt and decrypt claims

```go
enc, _ := jwt.NewECDHESEncrypter(recipientPub, jwt.ECDHESA256KW, jwt.A256GCM, "")
compact, _ := jwt.EncryptClaims(claims, enc)

dec, _ := jwt.NewECDHESDecrypter(recipientPriv, "")
var out MyClaims
err := jwt.DecryptClaims(ctx, compact, &out, dec)
```

`EncryptClaims[C any](claims C, enc Encrypter) (string, error)` and
`DecryptClaims[C any](ctx context.Context, compact string, dst *C, dec Decrypter, opts ...ParseOption) error`
mirror `Sign`/`Parse`'s generic, dst-pointer shape — the claims type is
inferred from `&out`, and `DecryptClaims` accepts the same `ParseOption`s
(`WithIssuer`, `WithAudience`, `WithClock`, `WithLeeway`,
`WithRequiredClaims`, ...) for validating claims once decrypted.

## Key management algorithms

| Constructor | Key management (`alg`) | Notes |
|---|---|---|
| `NewRSAOAEP256Encrypter` / `Decrypter` | `RSA-OAEP-256` | RSA keys below 2048 bits are rejected |
| `NewECDHESEncrypter` / `Decrypter` | `ECDH-ES` or `ECDH-ES+A256KW` (pass `jwt.ECDHESA256KW` as the `KeyAlgorithm`) | direct-agreement or key-wrapped |
| `NewA256KWEncrypter` / `Decrypter` | `A256KW` | AES-256 key wrap |
| `NewDirectEncrypter` / `Decrypter` | `dir` | the CEK *is* the shared key — no wrapping |

Content encryption is AES-GCM, chosen via `ContentAlgorithm` (e.g.
`jwt.A256GCM`) at encrypter construction. `kid` is variadic on every
constructor, same convention as the JWS signers.

Both AES Key Wrap (RFC 3394) and the Concat KDF (RFC 7518 §4.6) used by
`ECDH-ES` are implemented directly in the package — no third-party crypto
dependency for JWE key management. (This is also where the library's own
`interop/` cross-check module caught a real bug during development: the
Concat KDF's `AlgorithmID` input must be the JWE header's `"alg"` value for
Key-Agreement-with-Key-Wrapping, not the wrap algorithm name. See
[[Testing and CI]].)

## Failure mode: fails closed

`DecryptClaims` and every `Decrypter` verify the AEAD tag before any
plaintext is returned. On any failure — bad tag, malformed structure,
disallowed algorithm, expired claims — the library returns a single
generic `ErrDecryptionFailed` (or the `Parse`-style claim-validation
error), never partial or unauthenticated plaintext. Callers cannot
distinguish "wrong key" from "tampered ciphertext" from the error alone —
that's deliberate, to avoid turning decryption errors into an oracle.

## Example

See `examples/jwe_roundtrip` (walked through in [[Examples]]) for a full
ECDH-ES+A256KW round trip against an ephemeral P-256 key.

## See also

- **[[Keys and JWKS]]** — building the `*rsa.PublicKey` / `*ecdsa.PublicKey`
  values these constructors take.
- **[[Design Decisions]]** — the fail-closed and no-filesystem invariants.
- **[[Testing and CI]]** — the interop bug this feature's cross-check module
  caught.
