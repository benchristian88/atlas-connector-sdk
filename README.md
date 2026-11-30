# Atlas Connector SDK

The Atlas Connector SDK gives connector developers the canonical schemas and
Python validation helpers for the **Connector Manifest** and the **Atlas
Integration Protocol (AIP)**. SDK **1.1.0** supports Manifest **1.0** and
**1.1** and AIP **1.0**.

| Component | Responsibility |
| --- | --- |
| SDK | Defines the contracts and checks manifests, configuration, and AIP fixtures locally. Its contracts are runtime-neutral. |
| Connector | Implements Test Connection and, when declared, reads a source system and emits discovery observations. |
| Atlas Impact | Installs and runs connectors, enforces authorisation and tenancy, manages credentials and scheduling, ingests observations, and supports operator reconciliation with accepted Atlas knowledge. |
| Official Connector Catalogue | Lists eligible connector releases and withdrawals. Atlas verifies Catalogue selection, package trust, and compatibility before offering installation. |

The SDK contains no connector implementations, execution engine, ingestion
service, credential store, or package trust verifier. For connector source,
publication, and Catalogue operations, see the [Atlas Connectors documentation](https://github.com/benchristian88/atlas-connectors/blob/main/docs/README.md).

## Install

The package requires **Python 3.12 or later**. The repository CI runs on
Python 3.12. The base package has no third-party dependencies. The optional
`validation` extra installs `jsonschema[format-nongpl]==4.25.1` for Manifest
and AIP schema validation.

For local development, run from this SDK checkout in a Python environment
you control.

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install '.[validation]'
```

Use `python -m pip install .` if you only need the bundled schemas or helpers
that do not use JSON Schema. For a consumer install, use the approved SDK
wheel pinned by version and SHA-256. [Consumer distribution](docs/build-and-contribution.md#consumer-distribution)

## Quick start

1. Choose Test Connection only or read-only discovery. Declare the capability,
   compatibility, and connection fields in your Manifest. [Developer guide](docs/getting-started.md)
2. Run the example to validate a Manifest, check configuration without loading
   a credential, and verify an AIP observation batch and completion together.
   [Worked example](docs/worked-example.md)
3. Use the reference for schema links and the guarantees of each validator.
   [Contract reference](docs/contracts.md)

See the [documentation index](docs/README.md) for the full guide, including
SDK build and contribution instructions.

## Licence

The SDK is licensed under the [Apache License, Version 2.0](LICENSE). See
also [NOTICE](NOTICE).
