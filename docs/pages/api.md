# API reference

Use the `httperrors` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

A registry holds up to 128 definitions. Each validation response accepts 1 through 32 issues. Text limits count UTF-8 bytes.

| Input          | Maximum length                                             |
| -------------- | ---------------------------------------------------------- |
| HTTPS base URI | 512 bytes                                                  |
| Code           | 64 bytes                                                   |
| Title          | 160 bytes                                                  |
| Detail         | 1,024 bytes on 4xx responses. Omit it on 5xx responses.    |
| Pointer        | 512 bytes after adding separators and JSON Pointer escapes |

Use only reviewed, public messages. See [catalog rules](guide.md#catalog-rules) for the accepted characters and status ranges.

## Functions and methods

### Registry.render_checked

Return the same reply as `render` for known keys. Unknown keys fail with `UnknownKey` for callers checking catalog coverage.

```text
pub fn Registry.render_checked<K: Copy + Eq>(registry: Registry<K>, key: K) -> Reply fails { Error }
```

### Registry.key_for_code

Look up a public code by exact spelling. Invalid and unknown codes both return `.None`.

```text
pub fn Registry.key_for_code<K: Copy + Eq>(registry: Registry<K>, code: str) -> Option<K>
```

### Registry.type_uri

Obtain the normalized problem type URI without serializing a response. Missing registrations fail with `UnknownKey`.

```text
pub fn Registry.type_uri<K: Copy + Eq>(registry: Registry<K>, key: K) -> str fails { Error }
```

### Issue.at

Build an issue from raw path components and a reason. An empty list refers to the document root.

```text
pub fn Issue.at(segments: [str], reason: Reason) -> Issue fails { Error }
```

### check_pointer

Validate a string-form pointer before passing it to a downstream consumer. URI fragments and malformed escapes fail.

```text
pub fn check_pointer(value: str) fails { Error }
```

### pointer_child

Extend an encoded parent by one unescaped member. Both the separator and escaped member count against the final byte limit.

```text
pub fn pointer_child(parent: str, member: str) -> str fails { Error }
```

### pointer_segments

Decode a validated pointer to raw names. The root has no segments. Empty names, literal percent signs and escaped tildes survive round trips.

```text
pub fn pointer_segments(value: str) -> Vec<str> fails { Error }
```

### Registry.len

Count the registered definitions.

```text
pub fn Registry.len<K>(registry: Registry<K>) -> u64
```

### Registry.lookup

Return a copy of the approved definition, or `.None` for an unknown key.

```text
pub fn Registry.lookup<K: Copy + Eq>(registry: Registry<K>, key: K) -> Option<Definition>
```

### Registry.new

Create an empty catalog. One optional trailing slash is removed.

```text
pub fn Registry.new<K: Copy + Eq>(base: str) -> Registry<K> fails { Error }
```

### Registry.register

Validate and copy one definition. A failed registration leaves the previous catalog unchanged. Codes and keys must both be unique.

```text
pub fn Registry.register<K: Copy + Eq>(mut registry: Registry<K>, key: K, definition: Definition) fails { Error }
```

### Registry.render

Render a registered problem with `type`, `title`, `status`, and `code`. The encoder omits an empty `detail`. Unknown keys return the same response as `internal()`.

```text
pub fn Registry.render<K: Copy + Eq>(registry: Registry<K>, key: K) -> Reply
```

### Registry.validation

Add an ordered `errors` extension to a registered 4xx problem. Repeated issues remain in the array. All pointers must pass validation before the function returns a response.

```text
pub fn Registry.validation<K: Copy + Eq>(
    registry: Registry<K>, key: K, issues: [Issue],
) -> Reply fails { Error }
```

### internal

Return a generic 500 with type `about:blank` and title `Internal Server Error`. The JSON contains only `type`, `title`, and `status`.

```text
pub fn internal() -> Reply
```

### pointer

Build an RFC 6901 pointer from unescaped segments. An empty list targets the document root. A single empty segment points to the empty member name.

```text
pub fn pointer(segments: [str]) -> str fails { Error }
```

## Types and errors

### Definition

Public, application-authored metadata. Code becomes both a JSON extension and the final path component of the problem type URI.

```text
pub struct Definition {
    pub code: str
    pub status: u16
    pub title: str
    pub detail: str = ""
}
```

### Error

Failures contain no keys, request values, or internal diagnostics.

```text
pub enum Error {
    InvalidBase
    InvalidCode
    InvalidStatus
    InvalidTitle
    InvalidDetail
    UnsafeDetail
    DuplicateKey
    DuplicateCode
    TooManyDefinitions
    UnknownKey
    InvalidValidationStatus
    MissingIssues
    TooManyIssues
    InvalidPointer
    PointerTooLong
}
```

| Error                                   | How to proceed                                                                          |
| --------------------------------------- | --------------------------------------------------------------------------------------- |
| `InvalidBase`                           | Check the HTTPS origin and path. Remove credentials, dot segments, query, and fragment. |
| `InvalidCode`, `InvalidStatus`          | Use a lowercase public identifier and an HTTP status from 400 through 599.              |
| `InvalidTitle`, `InvalidDetail`         | Check byte length and whitespace. Remove control characters. Supply a nonempty title.   |
| `UnsafeDetail`                          | Remove custom detail from a 5xx definition.                                             |
| `DuplicateKey`, `DuplicateCode`         | Assign a distinct key and code to each definition.                                      |
| `TooManyDefinitions`                    | Keep each catalog within 128 entries.                                                   |
| `UnknownKey`, `InvalidValidationStatus` | Register a 4xx definition before reporting field issues.                                |
| `MissingIssues`, `TooManyIssues`        | Supply 1 through 32 issues or use `render` for a problem without issues.                |
| `InvalidPointer`, `PointerTooLong`      | Build the pointer from raw segments and check its escaped length.                       |

### Issue

A JSON Pointer in string form, paired with a validation reason. Use the empty string for the root. Other pointers must begin with `/`. Only `~0` and `~1` are valid tilde escapes. The library rejects control characters and does not inspect the original JSON document.

```text
pub struct Issue {
    pub pointer: str
    pub reason: Reason
}
```

### Reason

Each reason selects a fixed public code and message. Never include the rejected value, exception text, or a filesystem path in a field pointer.

```text
pub enum Reason { Required, Type, Format, TooShort, TooLong, OutOfRange, Conflict, Invalid }
```

| Reason       | Public code    | Public detail                           |
| ------------ | -------------- | --------------------------------------- |
| `Required`   | `required`     | This field is required.                 |
| `Type`       | `type`         | Use the expected data type.             |
| `Format`     | `format`       | Use the expected format.                |
| `TooShort`   | `too_short`    | The value is too short.                 |
| `TooLong`    | `too_long`     | The value is too long.                  |
| `OutOfRange` | `out_of_range` | The value is outside the allowed range. |
| `Conflict`   | `conflict`     | The value conflicts with another field. |
| `Invalid`    | `invalid`      | The value is invalid.                   |

### Registry

A bounded catalog keyed by application values, typically an enum. Keys are only compared for equality. They never enter the JSON encoder.

```text
pub struct Registry<K>  // opaque
```

### Reply

A complete response payload. Send the body directly as JSON bytes.

```text
pub struct Reply {
    pub status: u16
    pub content_type: str
    pub body: str
}
```

## Constants

### MAX_BASE_BYTES

```text
pub const MAX_BASE_BYTES: u64 = 512
```

### MAX_CODE_BYTES

```text
pub const MAX_CODE_BYTES: u64 = 64
```

### MAX_DEFINITIONS

```text
pub const MAX_DEFINITIONS: u64 = 128
```

### MAX_DETAIL_BYTES

```text
pub const MAX_DETAIL_BYTES: u64 = 1024
```

### MAX_ISSUES

```text
pub const MAX_ISSUES: u64 = 32
```

### MAX_POINTER_BYTES

```text
pub const MAX_POINTER_BYTES: u64 = 512
```

### MAX_TITLE_BYTES

```text
pub const MAX_TITLE_BYTES: u64 = 160
```

### PROBLEM_JSON

```text
pub const PROBLEM_JSON: str = "application/problem+json"
```
