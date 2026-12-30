# blood-http-errors

[![Blood checks](https://github.com/mstuart/blood-http-errors/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/mstuart/blood-http-errors/actions/workflows/check.yml)

Turn a Blood error key into an HTTP status, media type, and [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) problem document. Register the messages clients may see.

[Install](#install-in-an-application) · [Get started](docs/pages/start.md) · [Problem details](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](#run-all-examples)

## Map an application error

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

A missing order returns HTTP 404. The public code `order_missing` identifies the problem in both the JSON body and the type URI. The enum key stays in the application.

```json
{
  "type": "https://api.test/problems/order_missing",
  "title": "Order not found",
  "status": 404,
  "code": "order_missing"
}
```

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The library has no package dependencies and requires no capabilities.

Run these commands from the directory containing your application's `package.blood`. The first fetch needs network access.

```sh
blood pkg add https://github.com/mstuart/blood-http-errors.git --name=httperrors --rev=fb1db8b452c0ee9a17e8834e467f1f3d2368ae04
blood check --frozen
```

Commit `package.blood` and `package.lock` together. To run the example, save [`registry_tests.blood`](examples/registry_tests.blood) in your application's source directory, match the namespace to your package name, and run `blood test --engine native --frozen`.

## Report invalid fields

Register definitions at startup. Use `render(key)` for one problem or [`validation(key, issues)`](examples/validation_tests.blood) to add an ordered `errors` array to a 4xx problem. Build each JSON Pointer from [raw path segments](examples/pointer_tests.blood) and choose a fixed reason such as `.Required`.

## Send the response

Set the response status and `Content-Type` from `Reply`. Send `reply.body` directly. A second JSON encoding turns the document into a string. Supply any required headers, such as `WWW-Authenticate` for a 401. The [Blood HTTP example](examples/client_tests.blood) decodes a generic response with `http.ProblemDetails`.

| If you need to | Use |
| --- | --- |
| Check a mapping before serving traffic | `lookup(key)` returns `.None` for an unknown key. |
| Send a problem for an unknown key | `render(key)` returns a [generic 500](examples/fallback_tests.blood) with type `about:blank`. |
| Recover when validation fails | Record diagnostics privately and send `httperrors.internal()`. |

## Catalog rules

Use an HTTPS base URI and up to 128 unique keys and codes. Choose statuses from 400 through 599. Custom detail is available only for 4xx responses. Each validation response accepts 1 through 32 issues.

Review every public string, including titles and field names. The library checks syntax and size. It cannot detect secrets in an approved message. See [catalog rules](docs/pages/guide.md#catalog-rules) and [error handling](docs/pages/api.md#error).

## Run all examples

From the repository root, run the [example project](examples/) with its [pinned dependencies](examples/package.blood). The first run needs GitHub access.

```sh
cd examples
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=5` and `failed=0`. To test local changes, return to the repository root and run `bash scripts/check-examples.sh`.

## Verify the package

Run the tests from the root of this repository.

```sh
blood check --frozen --offline
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script runs the first test without capabilities, then fetches Blood's official `http` package for the integration example. Allow Git access to the official repository. The tests use local fixtures.

## Build the documentation

Use Node.js 24, npm, and Info-ZIP's `zip` command. If Chromium is already installed, set `CHROMIUM_PATH` to its executable and skip the browser installation.

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

`npm run check` runs Ultracite. `npm test` builds the site and runs the browser tests. By default, `npm start` serves `http://127.0.0.1:4189`.

## License

[MIT](LICENSE)
