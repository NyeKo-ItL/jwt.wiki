# jwttest

`jwttest` provides fakes and conformance suites for testing implementations
that connect their own components to `jwt`'s injectable interfaces.

Import:

```go
import (
    "context"
    "testing"
    "time"

    "github.com/NyeKo-ItL/jwt"
    "github.com/NyeKo-ItL/jwt/jwttest"
)
```

The snippets below use these imports.

This package is intended for tests. Use it from `*_test.go` files or from a
separate test module. It imports `testing` and is not part of the execution
path of the `jwt` library itself.

## FakeKeyProvider

`FakeKeyProvider` implements `jwt.KeyProvider` in memory. Keys are indexed by
their `Kid`.

```go
func TestMyProvider(t *testing.T) {
    key := jwt.FromHMACSecret(
        []byte("0123456789abcdef0123456789abcdef"),
        "k1",
    )
    provider := jwttest.NewFakeKeyProvider(key)

    got, found, err := provider.Lookup(context.Background(), "k1")
    if err != nil || !found || got.Kid != "k1" {
        t.Fatalf("Lookup = %+v, %v, %v", got, found, err)
    }
}
```

Useful behavior in tests:

- `Err` forces `Lookup` to return that error;
- an empty `kid` resolves the key if the provider contains exactly one key;
- an empty `kid` is ambiguous when multiple keys are present;
- a missing key returns `(jwt.Key{}, false, nil)`.

## FakeRevocationStore

`FakeRevocationStore` implements `jwt.RevocationStore` in memory.

```go
func TestRevocation(t *testing.T) {
    now := time.Unix(1_700_000_000, 0)
    store := jwttest.NewFakeRevocationStore()
    store.Now = func() time.Time { return now }

    if err := store.Revoke(
        context.Background(),
        "jti-1",
        jwt.ReasonLogout,
        now.Add(time.Hour),
    ); err != nil {
        t.Fatal(err)
    }

    revoked, err := store.IsRevoked(context.Background(), "jti-1")
    if err != nil || !revoked {
        t.Fatalf("IsRevoked = %v, %v", revoked, err)
    }
}
```

Useful behavior in tests:

- `Now` allows the clock to be controlled;
- a zero expiration means permanent revocation;
- an expired revocation is removed when read;
- `Err` forces `Revoke` and `IsRevoked` to return that error;
- the store is protected for concurrent access.

## NewSigningPair

`NewSigningPair` generates an Ed25519 key pair and returns:

1. a `jwt.Signer`;
2. a `jwt.KeyProvider` containing the corresponding public key.

The helper avoids repeating key generation in middleware, handler, or
higher-level code tests.

```go
func TestHandler(t *testing.T) {
    signer, keys := jwttest.NewSigningPair(t, "test-key")

    token, err := jwt.Sign(jwt.RegisteredClaims{}, signer)
    if err != nil {
        t.Fatal(err)
    }

    var claims jwt.RegisteredClaims
    if err := jwt.Parse(
        context.Background(),
        token,
        &claims,
        keys,
        jwt.WithAllowedAlgorithms(jwt.EdDSA),
    ); err != nil {
        t.Fatal(err)
    }
}
```

The first argument is the current `testing.TB`. The helper calls `Helper()`
and stops the test with `Fatalf` if key generation or signer construction
fails.

## KeyProvider suite

`RunKeyProviderConformance` verifies the behavior expected by `jwt`'s key
resolution path.

Signature:

```go
func RunKeyProviderConformance(
    t *testing.T,
    name string,
    newProvider func(keys ...jwt.Key) jwt.KeyProvider,
)
```

Example with a custom implementation:

```go
func TestDatabaseKeyProvider(t *testing.T) {
    jwttest.RunKeyProviderConformance(
        t,
        "DatabaseKeyProvider",
        func(keys ...jwt.Key) jwt.KeyProvider {
            return newDatabaseKeyProviderForTest(keys...)
        },
    )
}
```

The suite checks, among other things:

- resolution by `kid`;
- the absence of an unknown key;
- resolution of an empty `kid` when exactly one key is available.

The factory is called with the keys for each subtest. It must create an
isolated provider from those keys and must not reuse mutable state between
subtests.

## RevocationStore suite

`RunRevocationStoreConformance` verifies the behavior expected by the
revocation helpers.

Signature:

```go
func RunRevocationStoreConformance(
    t *testing.T,
    name string,
    newStore func() jwt.RevocationStore,
)
```

Example:

```go
func TestRedisRevocationStore(t *testing.T) {
    jwttest.RunRevocationStoreConformance(
        t,
        "RedisRevocationStore",
        func() jwt.RevocationStore {
            return newRedisRevocationStoreForTest()
        },
    )
}
```

The suite checks, among other things:

- an unknown identifier is not revoked;
- a future revocation is active;
- an already expired revocation is inactive;
- a zero expiration produces a permanent revocation.

The factory must return a new store for each subtest. This isolation prevents
state or a clock from one scenario from affecting the next ones.

## Limitations

The shared suites verify the common interface contract. They do not replace
backend-specific tests for:

- network errors and reconnection for a remote provider;
- storage concurrency and atomicity;
- database serialization or migrations;
- size limits and cache policies;
- backend-specific failure behavior.

Use `jwttest` for the common contract, then add tests specific to your
implementation.
