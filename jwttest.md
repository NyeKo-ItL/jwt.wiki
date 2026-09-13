# jwttest

`jwttest` fournit des fakes et des suites de conformité pour tester les
implémentations qui branchent leurs propres composants sur les interfaces
injectables de `jwt`.

Import :

```go
import (
    "context"
    "testing"
    "time"

    "github.com/NyeKo-ItL/jwt"
    "github.com/NyeKo-ItL/jwt/jwttest"
)
```

Les extraits ci-dessous utilisent ces imports.

Le package est destiné aux tests. Utilisez-le depuis des fichiers `*_test.go`
ou depuis un module de test séparé. Il importe `testing` et ne fait pas partie
du chemin d'exécution de la bibliothèque `jwt` seule.

## FakeKeyProvider

`FakeKeyProvider` implémente `jwt.KeyProvider` en mémoire. Les clés sont
indexées par leur `Kid`.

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

Comportement utile en test :

- `Err` force `Lookup` à retourner cette erreur ;
- un `kid` vide résout la clé si le provider contient exactement une clé ;
- un `kid` vide est ambigu si plusieurs clés sont présentes ;
- une clé absente retourne `(jwt.Key{}, false, nil)`.

## FakeRevocationStore

`FakeRevocationStore` implémente `jwt.RevocationStore` en mémoire.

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

Comportement utile en test :

- `Now` permet de contrôler l'horloge ;
- une expiration nulle signifie une révocation permanente ;
- une révocation expirée est supprimée lors de la lecture ;
- `Err` force `Revoke` et `IsRevoked` à retourner cette erreur ;
- le store est protégé pour permettre des accès concurrents.

## NewSigningPair

`NewSigningPair` génère une paire Ed25519 et retourne :

1. un `jwt.Signer` ;
2. un `jwt.KeyProvider` contenant la clé publique correspondante.

Le helper évite de répéter la génération de clé dans les tests de middleware,
de handlers ou de code de haut niveau.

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

Le premier argument est le `testing.TB` courant. Le helper appelle `Helper()`
et arrête le test avec `Fatalf` si la génération ou la construction du signer
échoue.

## Suite KeyProvider

`RunKeyProviderConformance` vérifie le comportement attendu par le chemin de
résolution des clés de `jwt`.

Signature :

```go
func RunKeyProviderConformance(
    t *testing.T,
    name string,
    newProvider func(keys ...jwt.Key) jwt.KeyProvider,
)
```

Exemple avec une implémentation personnalisée :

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

La suite vérifie notamment :

- la résolution par `kid` ;
- l'absence d'une clé inconnue ;
- la résolution d'un `kid` vide quand une seule clé est disponible.

La factory est appelée avec les clés de chaque sous-test. Elle doit créer un
provider isolé à partir de ces clés et ne doit pas réutiliser un état mutable
entre les sous-tests.

## Suite RevocationStore

`RunRevocationStoreConformance` vérifie le comportement attendu par les
helpers de révocation.

Signature :

```go
func RunRevocationStoreConformance(
    t *testing.T,
    name string,
    newStore func() jwt.RevocationStore,
)
```

Exemple :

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

La suite vérifie notamment :

- un identifiant inconnu n'est pas révoqué ;
- une révocation future est active ;
- une révocation déjà expirée est inactive ;
- une expiration nulle produit une révocation permanente.

La factory doit retourner un store neuf pour chaque sous-test. Cette isolation
évite qu'un état ou une horloge d'un scénario affecte les suivants.

## Limites

Les suites partagées vérifient le contrat commun des interfaces. Elles ne
remplacent pas les tests propres au backend :

- erreurs réseau et reconnexion pour un provider distant ;
- concurrence et atomicité du stockage ;
- sérialisation ou migrations de la base ;
- limites de taille et politiques de cache ;
- comportement spécifique du backend en cas de panne.

Utilisez `jwttest` pour le contrat commun, puis ajoutez les tests spécifiques à
votre implémentation.
