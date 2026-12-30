# blood-http-errors

Map application errors to [RFC 9457 problem details](https://www.rfc-editor.org/rfc/rfc9457) with a catalog of approved public messages. The `httperrors` package returns an HTTP status, the `application/problem+json` media type, and an encoded JSON body. Unknown keys produce a generic 500 response.

[Get started](docs/pages/start.md) · [Error handling guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](examples/)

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

Use `catalog.lookup(key)` to check a mapping before serving traffic. For an unknown key, `catalog.render(key)` returns the same generic response as `httperrors.internal()`. The [fallback example](examples/fallback_tests.blood) checks that the private key stays out of the response.

## Report invalid fields

Use `catalog.validation` for a registered 4xx problem. It adds an ordered `errors` array. Each entry includes an [RFC 6901 JSON Pointer](https://www.rfc-editor.org/rfc/rfc6901) in string form, a code, and a message selected by the reason.

```blood
namespace examples

test "point to a field inside an array" {
    let catalog = httperrors.Registry.new<u8>("https://api.test/problems")?
    catalog.register(1, httperrors.Definition {
        code: "invalid_order", status: 422, title: "Check the order",
    })?
    let path = httperrors.pointer(["items", "0", "quantity"])?
    let issue = httperrors.Issue { pointer: path, reason: .OutOfRange }
    let reply = catalog.validation(1, [issue])?
    assert reply.body.contains("/items/0/quantity")
    assert reply.body.contains("out_of_range")
}
```

The pointer `/items/0/quantity` identifies the quantity on the first item. Pass raw segments to `pointer`. It escapes each tilde as `~0` and each slash as `~1`. An empty list targets the document root.

Use approved schema names in pointers. Keep rejected values and internal diagnostics out of titles, details, codes, and paths. The library checks syntax and size. Your application decides which information is safe to publish.

## Send the response

Set the HTTP status and `Content-Type` from the returned `Reply`. Send `reply.body` directly. Encoding it again turns the document into a JSON string. Supply any additional HTTP headers your status requires, such as `WWW-Authenticate` for a 401.

Blood's official `http` package already provides `ProblemDetails` and `ProblemPolicy`. The catalog adds typed lookup, a stable public code, and a fixed vocabulary for field errors. See the [HTTP integration example](examples/client_tests.blood) for a response that Blood's `http.ProblemDetails` decoder can read.

## Catalog rules

| Input | Rule |
| --- | --- |
| Base URI | Up to 512 bytes. Use `https://`, an ASCII host, an optional nonzero port, and a path of unreserved characters separated by single slashes. Omit credentials, query strings, and fragments. |
| Definitions | Up to 128 entries. Both keys and codes must be unique. |
| Code | Up to 64 bytes. Start with a lowercase ASCII letter. Continue with lowercase letters, digits, hyphens, or underscores. |
| Status | 400 through 599 |
| Title | Required, up to 160 bytes |
| Detail | Optional for 4xx responses, up to 1,024 bytes. Nonempty 5xx detail fails registration with `UnsafeDetail`. |
| Validation | 1 through 32 issues. Each encoded pointer can contain up to 512 bytes. |

Titles and details reject control characters and leading or trailing ASCII whitespace. A rejected registration leaves the catalog unchanged. Validation fails for an unknown key, a server error, or an invalid issue list. Use `internal()` when the application cannot produce a valid public response.

## Verify the package

From the library root, run the tests and the consumer examples.

```sh
blood check --frozen --offline
blood lint --frozen
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script tests the registry in an isolated application, then adds Blood's official `http` package for the integration example. The first fetch needs access to the package repository.

## Build the documentation

Use Node.js 24, npm, and Info-ZIP's `zip` command. From the library root, run the following commands and open [the local site](http://127.0.0.1:4189).

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

[MIT license](LICENSE)
