# Contract reference

SDK 1.1.0 bundles these canonical JSON Schemas. Use them for field definitions,
allowed values, and limits. The Python validators add cross-field and
cross-message checks.

| Contract | Schema resource name | Canonical schema |
| --- | --- | --- |
| Manifest 1.0 | `connector-manifest-v1` | [connector-manifest-v1.schema.json](../src/atlas_connector_sdk/schemas/connector-manifest-v1.schema.json) |
| Manifest 1.1 | `connector-manifest-v1.1` | [connector-manifest-v1.1.schema.json](../src/atlas_connector_sdk/schemas/connector-manifest-v1.1.schema.json) |
| AIP 1.0 | `aip-v1` | [aip-v1.schema.json](../src/atlas_connector_sdk/schemas/aip-v1.schema.json) |

## Connector Manifest

The Manifest describes a specific connector release. It records identity,
publisher, capabilities, compatibility, configuration and discovery
declarations, implementation entry points and dependencies, licensing, and
distribution metadata. The validator selects the schema from `manifest_version`.

- **1.0** requires Test Connection and read-only discovery. It requires the
  fixed `test_connection` and `discover` entry point names and all four
  discovery declaration arrays. It accepts `example` and `qualified` source
  qualification.
- **1.1** adds `unqualified` and `untested` source qualification and supports
  Test Connection only. With `discover: false`, scheduling and complete
  snapshots must be `false`, the `discover` entry point must be omitted, and
  discovery declarations must be omitted or empty. Read-only discovery
  retains the discovery requirements of 1.0.

`validate_manifest` checks declaration key uniqueness and reference integrity.
For example, relationship endpoints must reference declared asset classes,
facts must reference declared classes in their own namespace and avoid reserved
canonical names, and scope filters must use allowed defaults. It checks
publisher consistency and the form of documentation, bundle, and provenance
URLs. These metadata URLs use HTTPS with no userinfo or fragment and the
default HTTPS port. The SDK performs no network or signature verification.

### Compatibility and source qualification

Manifest `compatibility` declares a range for each of the SDK, Atlas
application, and `integration-runtime-v1` baseline. Each range uses an
inclusive `minimum` and an `exclusive_maximum` in SemVer order. A range must
increase strictly. `version_in_range` checks a supplied version against a
single range. Build metadata is ignored for ordering, and a prerelease sorts
before the corresponding release. Both Manifest versions declare `aip: ["1.0"]`.
Atlas determines install and activation eligibility for its deployment.

Source versions are independent of those ranges. `source_compatibility`
returns a classification using exact version strings in `source_versions`.

| Result | Condition |
| --- | --- |
| `unknown` | No source version was supplied (`None`). |
| `known_incompatible` | The detected version matches a `known_incompatible` entry. This takes precedence over a qualified entry. |
| `supported` | `qualification` is `qualified` and the version appears in `qualified_versions`. |
| `untested` | Any other detected version, including versions declared by an `example`, `unqualified`, or `untested` Manifest unless listed as incompatible. |

The `newer_untested_policy` declaration uses `allow_with_warning`. The helper
classifies versions without comparing their order or authorising a run.
Qualification and provenance fields are declarations that require independent
evidence for production use.

### Configuration and secret fields

Validate the Manifest before passing it to `validate_configuration`. The
helper accepts a dictionary of ordinary values plus either a separate
`credentials` dictionary or `configured_fields` containing names of saved
secret fields. An explicit credentials dictionary is a complete replacement
and takes precedence over `configured_fields`, even when empty. The
presence-only path checks field names without retrieving credential values.

The helper adds non-secret defaults and enforces field type, requiredness,
visibility, enum options, and applicable length or numeric bounds. It rejects
unknown keys, secret keys submitted as ordinary configuration, ordinary keys
submitted as credentials, and supplied values for hidden fields. For `url`
fields it requires an HTTPS endpoint with a hostname and disallows userinfo,
queries, and fragments. Source-specific HTTPS ports are permitted. Checks for
host, fingerprint, and credential values are limited to string validation.
String values must be non-empty, at most 2,048 characters, and free of
characters below U+0020. This restriction also applies to `ssh_private_key`
values, so multiline PEM values fail the SDK's check.

The returned dictionary contains ordinary configuration only. Secret fields
use `secret` or `ssh_private_key` and cannot declare defaults or options.
Credential storage, access control, and delivery are runtime responsibilities.

## Atlas Integration Protocol 1.0

An AIP run uses `observations` messages and a `completion` message. Messages
carry the connector's ID, version, and bundle digest, an integration UUID,
a run UUID, an observation timestamp, and a coverage descriptor. `source` is
optional and reports the detected version when available. The descriptor
identifies the coverage with a key, a snapshot mode, and the covered domains.
Choose a stable key for the effective scope and filters. The SDK checks that
the coverage descriptor stays consistent across the stream. The connector
and runtime determine which declared scopes and filters apply to the run.

Observation batches have one-based sequences and arrays for assets, networks,
interfaces, and relationships. Send empty arrays for domains without records.
Any non-empty array must be in the batch's declared coverage. Object kinds,
facts, and relationship classes must agree with the Manifest. Completion
reports the run status, completeness, and last sequence, with diagnostics
where applicable.

### Source identity and stable identifiers

Use a source-native identifier, with a stable namespace where needed, as each
record's `external_id`. Choose one that survives display-name changes and is
unique within its observation domain for the discovery coverage. Integration
and run UUIDs identify the execution context. They serve a different purpose
from the record identifier. Pass `source.version` to `source_compatibility`
when classifying the detected version.
Correlation hints such as hostname, MAC address, and management IP are
evidence only.

When validating a stream, the SDK checks for duplicate external IDs within
each domain after deduplicating repeated batch receipts. It also checks that
interface references and directed relationship endpoints resolve within the
stream, with declared asset classes on the appropriate relationship sides.
Stable IDs across separate runs and records' real-world identity require
connector tests and consumer policy.

### Discovery results

Describe the result for the run's declared coverage. `coverage.snapshot_mode`
describes the coverage mode, and `completeness` reports what was achieved.

| Completion status | Completeness | Meaning |
| --- | --- | --- |
| `completed` | `complete` | The connector successfully enumerated the full declared coverage. Requires `snapshot_mode: "full"`, a complete-snapshot capability, and a stream free of coverage-invalidating warnings. |
| `completed` | `partial` | The run completed with limited coverage or insufficient evidence of completeness. Missing records do not establish absence. |
| `failed` | `failed` | The run failed and reports at least one error. |
| `cancelled` | `unknown` | The run was cancelled and actual completeness is unknown. |

A successful run must include at least one batch, including when it found
zero records. Use `last_sequence: 0` for failed or cancelled runs that emitted
no batches. Warnings such as `permission_limited`, `invalid_source_record`,
and `timeout` prevent `complete` in the stream validator. A
`source_version_untested` warning alone does not invalidate coverage there.
The validator checks the report's consistency. The connector is responsible
for establishing coverage, and Atlas governs ingestion and reconciliation.

## Validation API

Import helpers from their modules. Use the `validation` extra for
`validator`, `validate_manifest`, `validate_batch`, and
`validate_example_stream`.

| Function | Checks and return value |
| --- | --- |
| `contracts.strict_json(raw, *, maximum=...)` | Parses JSON text or bytes with a default limit of 256 KiB. Rejects duplicate object keys, non-finite numbers, and invalid JSON. Returns the decoded value. |
| `contracts.schema_bytes(name)` | Loads a bundled schema by resource name and verifies its pinned SHA-256. Returns bytes. |
| `contracts.validator(name)` | Returns a cached Draft 2020-12 validator with format checking enabled. Use the higher-level helpers for semantic validation. |
| `contracts.validate_manifest(manifest)` | Checks the selected schema, formats, and declaration semantics. Returns the input Manifest on success. |
| `contracts.version_in_range(value, bounds)` | Returns whether a version falls within the declared SemVer bounds. |
| `configuration.validate_configuration(manifest, config, credentials=None, *, configured_fields=())` | Returns normalised non-secret configuration from a validated Manifest. |
| `configuration.source_compatibility(manifest, version)` | Returns the source-version classification. |
| `aip.validate_batch(message, manifest)` | Checks one observation or completion message against AIP 1.0 and the validated Manifest, including release binding and the discovery capability. Returns the message. |
| `aip.validate_example_stream(messages, manifest)` | Checks a fixture's messages together. Requires one completion, matching run context, and contiguous batch receipts through `last_sequence`. Identical repeated receipts are allowed, and conflicting payloads at the same sequence are rejected. Returns observations grouped by domain in sequence order. |
| `aip.body_hash(message)` | Returns a SHA-256 hex digest of the SDK's deterministic JSON serialization. The stream validator uses it to compare repeated receipts. |

The high-level checks report contract failures through `contracts.ContractError`.
Use its `code` for diagnostics without logging submitted values. Treat the
Manifest and AIP stream helpers as local contract checks. Atlas enforces
authentication, authorisation, customer and site boundaries, ingestion and
persistence rules, and reconciliation. Package and Catalogue trust require
verification of the actual artifacts and provenance by the consumer.
See the [worked example](worked-example.md) for the validation sequence.
