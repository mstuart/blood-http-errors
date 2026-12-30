# API reference

Use the `httperrors` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

Use only reviewed, public messages in the registry. A registration with a 5xx status cannot contain custom detail. Keep private values and diagnostics in your application logs.

## Functions and methods

### Registry.len

Count the registered definitions.

```text
pub fn Registry.len<K>(registry: Registry<K>) -> u64
```

### Registry.lookup

Return a copy of the approved definition, or None for an unknown key.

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

Render an approved problem or fall back to internal() for an unknown key.

```text
pub fn Registry.render<K: Copy + Eq>(registry: Registry<K>, key: K) -> Reply
```

### Registry.validation

Add an ordered errors extension to a registered 4xx problem. All pointers must pass validation before the function returns a response.

```text
pub fn Registry.validation<K: Copy + Eq>( registry: Registry<K>, key: K, issues: [Issue], ) -> Reply fails { Error }
```

### internal

Return a generic 500 with no application metadata or diagnostic text.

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

### Issue

A JSON Pointer in string form, paired with a validation reason.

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
