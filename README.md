<!--
   Copyright 2026 UCP Authors

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
-->

<p align="center">
  <h1 align="center">UCP Python SDK</h1>
</p>

<p align="center">
  <b>Official Python library for the Universal Commerce Protocol (UCP).</b>
</p>

<p align="center">
  <a href="https://pypi.org/project/ucp-sdk/"><img src="https://img.shields.io/pypi/v/ucp-sdk" alt="PyPI version"></a>
  <a href="https://pypi.org/project/ucp-sdk/"><img src="https://img.shields.io/pypi/pyversions/ucp-sdk" alt="Python versions"></a>
  <a href="https://github.com/Universal-Commerce-Protocol/python-sdk/blob/main/LICENSE"><img src="https://img.shields.io/github/license/Universal-Commerce-Protocol/python-sdk" alt="License"></a>
</p>

## Overview

This repository contains the Python SDK for the
[Universal Commerce Protocol (UCP)](https://ucp.dev). It provides Pydantic
models for UCP schemas, making it easy to build UCP-compliant applications in
Python.

### UCP Version Compatibility

Starting with the `2026-08-25` UCP specification release, PyPI releases use
spec-aligned `YYYYMMDD.MINOR.PATCH` versioning (for example, `20260825.0.0` for
UCP `2026-08-25`), while `main` tracks the `draft` UCP schema (`0.0.0.dev0`)
pinned in [`ucp-lock.json`](ucp-lock.json):

| SDK Version                      | UCP Schema Version                 | Channel             |
| -------------------------------- | ---------------------------------- | ------------------- |
| **`YYYYMMDD.MINOR.PATCH`**       | **`YYYY-MM-DD`** (`>= 2026-08-25`) | PyPI                |
| `0.0.0.dev0` (`main` git commit) | `draft` (`ucp@main` in `ucp-lock`) | Git (`main`)        |
| `0.5.x`                          | `2026-08-25`                       | PyPI (legacy `0.x`) |
| `0.4.x`                          | `2026-04-08`                       | PyPI                |
| `0.3.x`                          | `2026-01-23`                       | PyPI                |
| `0.2.x` / `0.1.x`                | `2026-01-11`                       | PyPI                |

## Installation

### Published Releases (PyPI)

Install the latest published UCP release from PyPI:

```bash
pip install ucp-sdk
```

Or with [uv](https://docs.astral.sh/uv/):

```bash
uv add ucp-sdk
```

To pin a specific UCP specification release epoch (for example, `2026-08-25`):

```bash
uv add "ucp-sdk>=20260825.0.0,<20260826.0.0"
```

### Unreleased `draft` Schemas (Git-Native)

To build against unreleased `draft` schemas on `main`, install directly from a
commit SHA on `Universal-Commerce-Protocol/python-sdk`:

```bash
uv add "ucp-sdk @ git+https://github.com/Universal-Commerce-Protocol/python-sdk.git@<commit-sha>"
```

## Usage

The example below parses a UCP checkout response and reads typed fields:

```python
from ucp_sdk.models import Checkout

# Parse a UCP checkout response
checkout = Checkout.model_validate(checkout_data)

# Access typed fields
print(checkout.status)  # "incomplete" | "ready_for_complete" | ...
print(checkout.currency)  # ISO 4217 currency code
for item in checkout.line_items:
    print(f"{item.item.title}: {item.quantity}")
```

### Available model packages

Generated Pydantic models and type aliases for the Shopping vertical
(`shopping`, `common`, and `transports` schemas) are lazily re-exported from
both `ucp_sdk.models` and `ucp_sdk.models.schemas`:

| Package / Resource       | Description                                                                                              |
| ------------------------ | -------------------------------------------------------------------------------------------------------- |
| `ucp_sdk.models`         | Top-level lazy re-export of all generated UCP models (checkout, cart, order, fulfillment, profile, etc.) |
| `ucp_sdk.models.schemas` | Lazy re-export of Pydantic v2 models generated from the bundled Shopping OpenAPI 3.1 specification       |
| `ucp_sdk/openapi.json`   | Bundled Shopping OpenAPI 3.1 specification (load via `importlib.resources.files("ucp_sdk")`)             |

### Validation

Pydantic models in `ucp_sdk.models` provide Tier 1 wire DTO structural typing
and tolerant-reader deserialization (preserving unknown extension fields for
forward compatibility) rather than full UCP protocol conformance.

In particular, open discriminated unions (such as `FulfillmentDestination`,
`FulfillmentMethod`, and `Provider`) are emitted as untagged unions with an open
`*Base` fallback (`type: str`), so payloads carrying a known `type`
discriminator that fail a variant-specific field constraint will deserialize
into `*Base` unless validated upfront against the bundled OpenAPI schemas.

To enforce normative UCP constraints (capability profile composition,
directional `ucp_request` / `ucp_response` visibility, `dependentRequired`,
`if`/`then`, `uniqueItems`, `contains`, `propertyNames`, `not.enum`, and
closed-schema rules):

1. **In-Memory Runtime Validation (Production Services)**: Load the bundled
   Shopping OpenAPI 3.1 specification directly from `ucp_sdk` via
   `importlib.resources.files("ucp_sdk").joinpath("openapi.json")` (no
   `ucp-schema` CLI needed for starter Shopping validation). Note that the
   bundled spec is compiled in catalog mode
   (`--schema-dir --vertical shopping`), so all standard Shopping extensions are
   optional and DTOs stay open; services that need profile-scoped composition
   (such as mandatory AP2 or custom extensions) should compile their own spec
   with `ucp-schema generate-openapi --profile profile.json -o openapi.json` or
   validate with `ucp-schema validate --profile`. Because `ucp-schema` resolves
   all UCP-specific annotations and capability extensions into standard JSON
   Schema 2020-12, you can validate incoming payloads in memory on every request
   using [`jsonschema`](https://python-jsonschema.readthedocs.io/) (installed
   separately from `ucp-sdk` via `pip install "jsonschema[format-nongpl]"` to
   enable `uri` and `date-time` format validation via MIT-licensed validators
   without pulling in GPL dependencies) or OpenAPI ASGI middleware before
   deserializing into Pydantic DTOs:

```python
from importlib.resources import files
import json
from jsonschema import Draft202012Validator
from referencing import Registry
from referencing.jsonschema import DRAFT202012
from ucp_sdk.models import Checkout

# At startup: register the bundled OpenAPI 3.1 document once in memory
spec = json.loads(
    files("ucp_sdk").joinpath("openapi.json").read_text(encoding="utf-8")
)
registry = Registry().with_resource(
    "urn:ucp:openapi", DRAFT202012.create_resource(spec)
)
checkout_validator = Draft202012Validator(
    {"$ref": "urn:ucp:openapi#/components/schemas/Checkout"},
    registry=registry,
    format_checker=Draft202012Validator.FORMAT_CHECKER,
)

# Per request: validate in-memory, then parse into typed Pydantic DTO
checkout_validator.validate(raw_payload)
checkout = Checkout.model_validate(raw_payload)
```

2. **CLI & CI Conformance Testing**: Verify fixture payloads or live traffic
   dumps from the command line or CI pipelines with
   [`ucp-schema validate`](https://crates.io/crates/ucp-schema):

```bash
# Self-describing response or JSON-RPC envelope
ucp-schema validate payload.json --op read

# REST request against a discovery profile (or --schema checkout.json --request --op create)
ucp-schema validate payload.json --profile profile.json --op create
```

## Development

### Prerequisites

This project uses [`uv`](https://docs.astral.sh/uv/) for dependency management
and [`ucp-schema`](https://crates.io/crates/ucp-schema)
(`cargo install ucp-schema`) to compile the OpenAPI 3.1 specification for model
generation.

### Setup

```bash
# Clone the repository
git clone https://github.com/Universal-Commerce-Protocol/python-sdk.git
cd python-sdk

# Install dependencies
uv sync
```

### Generating Pydantic Models

The bundled OpenAPI specification (`src/ucp_sdk/openapi.json`) and Pydantic
models are automatically generated from the UCP Specification (`>= 2026-04-08`)
using `ucp-schema generate-openapi` and `datamodel-codegen` (configured in
[`pyproject.toml`](pyproject.toml)), with provenance recorded in
[`ucp-lock.json`](ucp-lock.json).

To regenerate the models:

```bash
uv sync

# Reproduce committed models from the exact commit pinned in ucp-lock.json
./generate_models.sh

# Advance ucp-lock.json and regenerate models from ucp@main (draft channel)
./generate_models.sh --ref main --write-lock

# Pin ucp-lock.json to a release branch
./generate_models.sh --ref release/2026-08-25 --write-lock

# Regenerate models from a local UCP checkout without modifying ucp-lock.json
./generate_models.sh --spec-dir /path/to/ucp
```

The generated code is automatically formatted using `ruff`.

### Running Tests

Run the test suite with:

```bash
uv run python -m unittest discover -s tests -p "test_*.py"
```

## Contributing

We welcome community contributions. See our
[Contribution Guide](https://github.com/Universal-Commerce-Protocol/.github/blob/main/CONTRIBUTING.md)
for details.

## License

UCP is an open-source project under the [Apache License 2.0](LICENSE).
