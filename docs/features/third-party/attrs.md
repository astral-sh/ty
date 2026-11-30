# attrs

ty has built-in support for [attrs](https://www.attrs.org/).

## Field declarations and constructors

ty infers the signature of an attrs class's generated `__init__` method from its fields.
In the example below, ty recognizes three properties of `Server`.

1. The class is frozen, so ty flags attempts to reassign `server.port`.
1. By default, attrs drops the leading underscore from a private field's parameter name.
    The constructor therefore accepts `host` for the `_host` field.
1. The `port` parameter defaults to `443` and is keyword-only.

```python
from attrs import field, frozen


@frozen
class Server:
    _host: str
    port: int = field(default=443, kw_only=True)


server = Server(host="example.com")  # Use host= for the _host field
server.port = 8443  # error: class is frozen

Server("example.com", port=8443)

Server("example.com", 8443)  # error: port is keyword-only
```

## Default values

A method decorated with `@<field>.default` can supply a field's default value.
For example, you can use `@port.default` in place of `default=443` on the `port` field above.

```python
@frozen
class Server:
    _host: str
    port: int = field(kw_only=True)

    @port.default
    def _default_port(self) -> int:
        # [some logic to determine the default port]
        return 443


Server("example.com")  # okay: `port` has a default value
```

## Validators

You can pass a validator to `field(validator=...)` or decorate a method with
`@<field>.validator`. ty does not do anything special here except check the
type of the field's value.

```python
@frozen
class Server:
    _host: str
    port: int = field(default=443, kw_only=True)

    @port.validator
    def _check_port(self, attribute: object, value: int) -> None:
        if not 1 <= value <= 65535:
            raise ValueError("port must be between 1 and 65535")


Server("example.com", port=8443)
Server("example.com", port="8443")  # error: port must be an int
Server("example.com", port=70000)  # passes type checking, raises ValueError at runtime
```

## Converters

You can specify a converter with `field(converter=...)` or, in attrs 26.2.0 and later,
with `@<field>.converter`. ty uses the converter's input type to check arguments to the
generated constructor. When you read the attribute, ty uses the field's annotated type.

```python
from typing import reveal_type


def parse_port(value: str | int) -> int:
    return int(value)


@frozen
class Server:
    _host: str
    port: int = field(default=443, kw_only=True, converter=parse_port)


# parse_port converts the string to an int
server = Server("example.com", port="8443")
reveal_type(server.port)  # revealed: int
```

## Known limitations

ty does not support fields without type annotations. If you still use old-style `@attr.s` classes, prefer `name: str = attr.ib()` over `name = attr.ib(type=str)`.
