# Python

## Tooling
- Python 3.12+ with `uv`.
- ruff (`E,F,I,UP,B,SIM`) plus black or ruff format.
- mypy or pyright in strict mode.
- Line length 100, double quotes.
- PEP 8 names: `snake_case`, `PascalCase`, `UPPER_SNAKE`, and `_private` for private names.

## Module order
1. Short docstring.
2. `from __future__ import annotations`.
3. Imports at the top, never inside functions: stdlib, then third-party, then local.
4. `logger = logging.getLogger(__name__)`.
5. Constants.
6. Types.
7. Code.

## Typing
- Built-in generics, `X | None`.
- `collections.abc` for `Callable` and `Iterable`.
- `Protocol` for interfaces, `Literal` or `Enum` for closed sets.

## Data
- `@dataclass(frozen=True, slots=True)` for value objects.
- Pydantic at IO boundaries.
- No loose dicts across boundaries.

## Arguments
- Keyword-only (`def f(*, a, b)`) for more than about 3 parameters or any flag.

## Idioms
- Decorator registries.
- Dicts of callables as strategies.
- `with` or `async with` for resources.
- Generators for streaming.

## Errors
- A custom hierarchy per package.
- Always `raise X(...) from exc`.
- Broad `except` only at an isolation boundary, with a reason.

## Logging
- `%`-style args: `logger.warning("plugin %s skipped: %s", name, exc)`. Not f-strings.

## Tests
- pytest with fixtures and `parametrize`, files named `tests/test_<module>.py`.
- Run with `uv run pytest -q`.
