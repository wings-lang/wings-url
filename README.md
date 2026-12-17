# wings-url 0.0.1

Bounded HTTP request targets and percent-decoded query parameters in Wings.

`target(value)` splits an origin-form request target at the first `?`. It requires a leading slash and up to 2048 printable ASCII bytes, with no spaces or fragments. It does not parse an absolute URL or normalize paths.

`parameter(query, name)` distinguishes `Parameter::Missing`, `Invalid`, `Duplicate` and `Found(bytes)`. Names and the selected value are percent-decoded. `decode(raw)` returns bytes or `null` on malformed escapes or input over 2048 bytes. `+` stays literal. Decoded bytes are not necessarily UTF-8.

## Use with Wings 0.0.6

From an application, set `COMMIT` to a reviewed 40-character commit from this repository. See the [example](examples/check/main.wings) for imports.

```sh
wings fetch . --add url "https://github.com/wings-lang/wings-url/archive/$COMMIT.tar.gz"
wings fetch . --vendor
wings check . --frozen
```

To check this checkout locally, run the following from its root. Expect `{"reply":true}`.

```sh
wings check .
echo '{"message":"check","args":[]}' | wings run examples/check
```
