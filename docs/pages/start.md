# Get started

Map application errors to safe RFC 9457 problem details in Blood, including field validation failures.

<!-- download -->

## Verify your checkout

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a supported C compiler. Extract the source archive and run these commands in the library directory.

```sh
blood pkg fetch
blood check --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

The script uses a temporary application and a fresh package cache. Allow Git access to fetch any dependencies. The examples use local fixtures.

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The library has no package dependencies and requests no capabilities.

Start with a Git checkout of `blood-http-errors`. If you downloaded a source archive, extract it to a new directory and create a local revision there first.

```sh
git init -b main
git add -- src package.blood package.lock LICENSE
git commit -m "Import blood-http-errors 0.1.0"
```

From your application's root, replace the example path with the absolute path to that checkout. Use a path without spaces.

```sh
lib=/absolute/path/to/blood-http-errors
blood pkg add "file://$lib" --name=httperrors --rev="$(git -C "$lib" rev-parse HEAD)"
blood check --frozen
```

For a shared project, use a Git URL accessible to every developer and CI runner. The remote must contain the pinned commit. Commit `package.blood` and `package.lock` together.

## Map an application error

Save this test as `registry_tests.blood` in your application's source directory. Change the namespace to match your package name.

```blood
namespace examples

@derive(Copy, Eq)
priv enum OrderError { Missing, Storage }

test "map a missing order to a public problem" {
    let catalog = httperrors.Registry.new<OrderError>("https://api.test/problems")?
    catalog.register(.Missing, httperrors.Definition {
        code: "order_missing", status: 404, title: "Order not found",
    })?
    let reply = catalog.render(.Missing)
    assert reply.status == 404
    assert reply.content_type == "application/problem+json"
    assert reply.body.contains("https://api.test/problems/order_missing")
}
```

Run `blood test --engine native --frozen`. The test verifies that a missing order produces a 404 response with a stable problem type. The JSON `status` member and the HTTP status come from the same definition.

Register definitions at startup. At the request boundary, map each application error to a catalog key. The key must support `Copy` and `Eq`. The catalog compares keys without converting them to text. Your application's public `code` becomes both a JSON extension and the final segment of the problem type URI.

Use `catalog.lookup(key)` to check a mapping before serving traffic. For an unknown key, `catalog.render(key)` returns the same generic response as `httperrors.internal()`. The fallback example checks that the private key stays out of the response.

Read the [guide](guide.md) for more examples and the [API reference](api.md) for signatures.
