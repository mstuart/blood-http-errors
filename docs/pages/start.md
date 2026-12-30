# Get started

Turn a Blood error key into an HTTP status, media type, and [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) problem document. Register the messages clients may see. This example runs as a native test without a live server.

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The library has no package dependencies and requires no capabilities.

If you already have a Blood application, open its root directory and skip the setup block. To try the example in a new directory, create a package named `examples`.

```sh
mkdir examples
cd examples
git init
printf '%s\n' 'Package { name: "examples", toolchain: "0.0.27", caps: [] }' > package.blood
```

Add the public Git dependency at a fixed revision. Allow network access for the first fetch.

```sh
blood pkg add https://github.com/mstuart/blood-http-errors.git --name=httperrors --rev=fb1db8b452c0ee9a17e8834e467f1f3d2368ae04
```

Check that `package.blood` lists `httperrors` and that `package.lock` records the revision. Commit both files together in a shared application.

## Map an application error

Save this test as `registry_tests.blood` next to the new manifest. For an existing application, use its source directory and change `namespace examples` to match the package name.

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

Check the package and run the test from the application root.

```sh
blood check --frozen
blood test --engine native --frozen
```

The new package should report one passing test. A missing order returns HTTP 404. The public code `order_missing` identifies the problem in both the JSON body and the type URI. The enum key stays in the application.

```json
{
  "type": "https://api.test/problems/order_missing",
  "title": "Order not found",
  "status": 404,
  "code": "order_missing"
}
```

Register definitions once at startup. The key type must support `Copy` and `Eq`. Here, `.Storage` has no definition. Calling `catalog.render(.Storage)` would return a generic 500. Use `catalog.lookup` to check for missing definitions before serving traffic.

See the [guide](guide.md) for integration examples and the [API reference](api.md) for limits and failures.

## Run all examples

You can run the [example project](https://github.com/mstuart/blood-http-errors/tree/main/examples) with its own `package.blood`. Extract the example ZIP into an empty directory and run these commands there. Git needs access to GitHub for the first install.

<!-- examples -->

```sh
git init -q
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=5` and `failed=0`. Once the dependencies are cached, rerun the tests with `blood test --engine native --frozen --offline`.

## Verify your checkout

To test the library itself, use the [public repository](https://github.com/mstuart/blood-http-errors) or extract the source archive below.

<!-- download -->

Run these commands from the library root.

```sh
blood check --frozen --offline
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script runs the first test without capabilities, then fetches Blood's official `http` package for the integration example. Allow Git access to the official repository. The tests use local fixtures.
