# Getting started with connector development

Use SDK 1.1.0 to validate your connector's declarations and output. Your
connector implementation belongs in a separate project and runs in an
Atlas-supported runtime. [SDK installation](../README.md#install) · [Worked example](worked-example.md)

## 1. Define what the connector can do

Identify the source product and versions, the authentication and TLS
requirements, and the smallest set of source permissions needed. For discovery,
list the inventory APIs you can read, how you will handle pagination and
permission failures, and which source identifiers remain stable across runs.

| Capability | Manifest and implementation |
| --- | --- |
| Test Connection only | Use Manifest 1.1 with `discover: false`, `scheduling: false`, and `complete_snapshot: false`. Declare and implement `test_connection` only. Omit the discovery declarations or use empty arrays. |
| Read-only discovery | Use Manifest 1.0 or 1.1 with `discover: "read_only"`. Declare both fixed entry points, `test_connection` and `discover`, and all four discovery declaration arrays. Set `scheduling` and `complete_snapshot` according to the implementation's supported behaviour. |

Test Connection should check access using the intended credentials and TLS
settings. Discovery should read source state with least-privilege credentials.
Confirm runtime support and the entry point implementation requirements in the
[Atlas Connectors developer guide](https://github.com/benchristian88/atlas-connectors/blob/main/docs/developers/connectors.md).

## 2. Set identity, compatibility, and qualification

- Give the connector a stable `id` and a SemVer `version` for the release.
  Give the publisher a stable ID and use the same ID in distribution provenance.
- Declare explicit version ranges for the SDK, Atlas application, and Atlas
  runtime baseline. Declare AIP `1.0` separately. Base each compatibility
  claim on the applicable consumer and runtime behaviour.
- Record source-version evidence separately from software compatibility. Use
  `example` for a teaching fixture and Manifest 1.1's `unqualified` or
  `untested` for work without evidenced qualification. Reserve `qualified`
  and the exact `qualified_versions` entries for supported claims backed by
  evidence. Record known incompatible versions with a reason.

The SDK checks declared version bounds and classifies detected source versions.
[Compatibility and source qualification](contracts.md#compatibility-and-source-qualification)

## 3. Declare and validate connection fields

Give each `connection_fields` entry a stable key, label, type, and explicit
`required` and `secret` flags. Use enum options, bounds, or `visible_when` where
they express an actual constraint. A visibility rule depends on another
unconditional, non-secret field. Keep credentials in secret fields and pass
them separately from ordinary configuration. Leave credential values out of
manifests, fixtures, observations, and diagnostics.

Call `validate_manifest` first, then `validate_configuration` with the validated
Manifest. To check a saved configuration, pass its configured secret field names
via `configured_fields`. To validate a new credential submission, pass the
complete `credentials` mapping separately. The function returns ordinary
configuration with non-secret defaults applied. See [configuration and secret
fields](contracts.md#configuration-and-secret-fields).

## 4. Describe discovery and its coverage

- **Object classes** describe source-specific assets, networks, and interfaces.
  Use stable, namespaced keys and supply the asset type recommendation for
  asset classes. Atlas resolves its own mappings.
- **Relationship classes** describe directed asset-to-asset links. Declare
  the allowed source and target asset classes and the recommended relationship
  type. Preserve the meaning of the declared direction in each observation.
- **Facts** describe source-specific values on declared object classes. Use a
  key in the same namespace as the classes, and declare its type,
  classification, and cardinality. Use the AIP fields for canonical attributes
  such as `name` and `hostname`.
- **Discovery scopes** describe what the connector can read, including the
  domains, object classes, any allowed filter values, and defaults. Enable
  required scopes by default. Use an empty `relationship_classes` or `facts`
  array if discovery has none to declare.

## 5. Emit observations and completion

Map source records to AIP observations. Use durable source identifiers for
`external_id`, including any source-native namespace needed to avoid
collisions. Keep identifiers stable when names change. Use the same IDs in
interface and relationship references. See [source identity and stable identifiers](contracts.md#source-identity-and-stable-identifiers).

Emit numbered observation batches and one completion. Bind all messages to
the same run, integration, connector release, source version when known, and
coverage. Choose a deterministic coverage key for the effective scope and
filters. Set `last_sequence` to the final batch sequence, or `0` if a failed
or cancelled run produced no batches. A successful empty discovery still
sends a batch with empty arrays for the covered result.

Claim complete coverage only when the connector supports complete snapshots
and has enumerated the entire requested coverage. Record permission limits,
failed reads, and other coverage problems with AIP diagnostic codes. Use a
partial completion if the run returns usable observations but could not
establish completeness. See [discovery results](contracts.md#discovery-results).

## 6. Test, package, and prepare for qualification

1. For raw JSON fixtures, parse each document with `strict_json`. Validate
   the Manifest with `validate_manifest` and connection field cases with
   `validate_configuration`. Use `source_compatibility` to test expected
   classifications for detected source versions.
2. For discovery, use `validate_batch` to check individual messages and
   `validate_example_stream` on the batches and completion together. Include
   fixtures for full and limited coverage, empty results, ID stability across
   runs, and rejected input. For Test Connection-only connectors, test the
   probe separately against the intended runtime and source.
3. Test the real implementation with the intended Atlas runtime and target
   source versions. Gather reproducible evidence for access, TLS, coverage,
   object identity, runtime compatibility, and expected failure behaviour.
4. Prepare the connector bundle with its Manifest, declared entry points,
   exact dependency information, licence notices, and SBOM. Supply the
   release's actual bundle digest and provenance evidence for independent
   review. Follow the connector project's build and release requirements.
   [Atlas Connectors publication and Catalogue guide](https://github.com/benchristian88/atlas-connectors/blob/main/docs/maintainers/publication.md)

Qualification, package verification, and Atlas installation require evidence
from the connector release and the target environment. [SDK validation API](contracts.md#validation-api)
