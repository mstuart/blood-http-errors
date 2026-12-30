# Problem guide

Map internal errors to public problem details and help clients correct invalid fields.

Run `bash scripts/check-examples.sh` in the library root to try each example in a separate consumer package. Start with the [installation instructions](start.md).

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

Blood's official `http` package already provides `ProblemDetails` and `ProblemPolicy`. The catalog adds typed lookup, a stable public code, and a fixed vocabulary for field errors. See the HTTP integration example for a response that Blood's `http.ProblemDetails` decoder can read.

## Catalog rules

| Input       | Rule                                                                                                                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Base URI    | Up to 512 bytes. Use `https://`, an ASCII host, an optional nonzero port, and a path of unreserved characters separated by single slashes. Omit credentials, query strings, and fragments. |
| Definitions | Up to 128 entries. Both keys and codes must be unique.                                                                                                                                     |
| Code        | Up to 64 bytes. Start with a lowercase ASCII letter. Continue with lowercase letters, digits, hyphens, or underscores.                                                                     |
| Status      | 400 through 599                                                                                                                                                                            |
| Title       | Required, up to 160 bytes                                                                                                                                                                  |
| Detail      | Optional for 4xx responses, up to 1,024 bytes. Nonempty 5xx detail fails registration with `UnsafeDetail`.                                                                                 |
| Validation  | 1 through 32 issues. Each encoded pointer can contain up to 512 bytes.                                                                                                                     |

Titles and details reject control characters and leading or trailing ASCII whitespace. A rejected registration leaves the catalog unchanged. Validation fails for an unknown key, a server error, or an invalid issue list. Use `internal()` when the application cannot produce a valid public response.

## Return a generic response for an unmapped key

Return a generic problem if a new application error reaches the server before you add a mapping.

```blood
namespace examples

test "return a generic response for an unmapped key" {
    let catalog = httperrors.Registry.new<u16>("https://api.test/problems")?
    let reply = catalog.render(9132)
    assert reply == httperrors.internal()
    assert reply.status == 500
    assert reply.body.contains("about:blank")
    assert !reply.body.contains("9132")
}
```

## Send the encoded document through Blood HTTP

Copy the status, media type and body into the official HTTP response. Decode the result with the standard problem details type.

```blood
namespace examples

test "send the encoded document through Blood HTTP" {
    let reply = httperrors.internal()
    let response = http.Response {
        status: reply.status,
        content_type: move reply.content_type,
        headers: "",
        body: .Text(move reply.body),
    }
    assert response.status == 500
    assert response.content_type == http.PROBLEM_MEDIA_TYPE
    let .Text(body) = response.body else { assert false; return }
    let problem = std.json.decode<http.ProblemDetails>(body)?
    assert problem.status == .Some(response.status)
}
```

See the [API reference](api.md) for the complete list of declarations.
