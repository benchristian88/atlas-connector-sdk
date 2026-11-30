# Worked example for virtual machine inventory

This read-only connector fixture models a source that returns one virtual
machine. It demonstrates how to declare a discovery capability, map a record
to an observation, and validate the result locally. The `.test` URLs,
compatibility bounds, digest, and provenance are fixture values. The example
has `qualification: "example"` and consists of offline contract fixtures.

Install the SDK with the `validation` extra, then save the following files in
one scratch directory. [Installation](../README.md#install)

## Declare the connector

Save as `manifest.json`. The connector has an HTTPS endpoint and a required
secret field. Its inventory scope covers virtual machine assets and declares
one source-specific fact. It has no relationship classes.

```json
{
  "manifest_version": "1.1",
  "id": "example.lab-inventory",
  "version": "0.1.0",
  "publisher": {"id": "example-lab", "name": "Example Lab"},
  "display": {
    "name": "Lab Inventory Example",
    "description": "A read-only virtual machine inventory fixture",
    "category": "virtualization",
    "documentation_uri": "https://inventory.example.test/docs"
  },
  "compatibility": {
    "sdk": {"minimum": "1.1.0", "exclusive_maximum": "2.0.0"},
    "atlas": {"minimum": "0.9.0", "exclusive_maximum": "1.0.0"},
    "aip": ["1.0"],
    "runtime": {
      "capability": "integration-runtime-v1",
      "baseline": {"minimum": "1.3.0", "exclusive_maximum": "2.0.0"}
    }
  },
  "source_versions": {
    "qualification": "example",
    "qualified_versions": [],
    "known_incompatible": [],
    "newer_untested_policy": "allow_with_warning"
  },
  "capabilities": {
    "test_connection": true,
    "discover": "read_only",
    "scheduling": false,
    "complete_snapshot": true
  },
  "connection_fields": [
    {"key": "endpoint", "label": "Endpoint", "type": "url", "required": true, "secret": false},
    {"key": "token", "label": "Read-only token", "type": "secret", "required": true, "secret": true}
  ],
  "object_classes": [
    {
      "key": "labvm.vm",
      "kind": "asset",
      "label": "Virtual machine",
      "required": true,
      "recommended_asset_type_key": "virtual-machine"
    }
  ],
  "relationship_classes": [],
  "facts": [
    {
      "key": "labvm.cpu_count",
      "label": "CPU count",
      "value_type": "integer",
      "class": "configuration",
      "cardinality": "single",
      "object_classes": ["labvm.vm"]
    }
  ],
  "discovery_scopes": [
    {
      "key": "inventory",
      "label": "Inventory",
      "required": true,
      "default_enabled": true,
      "domains": ["assets"],
      "object_classes": ["labvm.vm"]
    }
  ],
  "implementation": {
    "runtime": "ansible",
    "entry_points": {"test_connection": "test_connection", "discover": "discover"},
    "dependencies": []
  },
  "licensing": {
    "licence": "Apache-2.0",
    "notices": ["NOTICE"],
    "sbom": {"format": "SPDX", "path": "sbom.spdx.json"}
  },
  "distribution": {
    "bundle_digest": "sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "asset_uri": "https://inventory.example.test/bundle.tar.gz",
    "provenance": {
      "method": "github-artifact-attestation-sigstore",
      "publisher_id": "example-lab",
      "repository": "example-lab/inventory",
      "workflow": ".github/workflows/release.yml",
      "source_commit": "0000000000000000000000000000000000000000",
      "evidence_uri": "https://inventory.example.test/attestation"
    }
  }
}
```

## Emit an observation and a completion

Save the observation batch as `observations.json`. The asset's `external_id`
comes from the source's VM ID. Its `name` can change across runs. The connector
reports the detected source release, which the SDK classifies as `untested`
for this example Manifest.

```json
{
  "protocol_version": "1.0",
  "message_type": "observations",
  "connector": {
    "id": "example.lab-inventory",
    "version": "0.1.0",
    "bundle_digest": "sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  },
  "integration_id": "11111111-1111-4111-8111-111111111111",
  "run_id": "22222222-2222-4222-8222-222222222222",
  "observed_at": "2026-10-01T12:00:00Z",
  "source": {"version": "3.2"},
  "coverage": {"key": "inventory", "snapshot_mode": "full", "domains": ["assets"]},
  "batch": {"sequence": 1},
  "assets": [
    {
      "external_id": "vm/1042",
      "object_class": "labvm.vm",
      "name": "lab-web",
      "facts": [
        {
          "key": "labvm.cpu_count",
          "value_type": "integer",
          "class": "configuration",
          "cardinality": "single",
          "value": 2
        }
      ]
    }
  ],
  "networks": [],
  "interfaces": [],
  "relationships": [],
  "warnings": [{"code": "source_version_untested"}]
}
```

Save the completion as `completion.json`. It binds to the same run and scope.
In this fixture the source returned the entire requested VM inventory in batch
1, so the completion is `complete` for the `assets` domain in that coverage.

```json
{
  "protocol_version": "1.0",
  "message_type": "completion",
  "connector": {
    "id": "example.lab-inventory",
    "version": "0.1.0",
    "bundle_digest": "sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  },
  "integration_id": "11111111-1111-4111-8111-111111111111",
  "run_id": "22222222-2222-4222-8222-222222222222",
  "observed_at": "2026-10-01T12:00:01Z",
  "source": {"version": "3.2"},
  "coverage": {"key": "inventory", "snapshot_mode": "full", "domains": ["assets"]},
  "status": "completed",
  "completeness": "complete",
  "last_sequence": 1
}
```

## Validate the fixture

Save as `validate_fixture.py` and run `python validate_fixture.py` from the
same directory. The script maps a mock source record to an AIP asset, checks
the saved messages, and validates a second outcome where a permission limit
prevented full enumeration.

```python
from copy import deepcopy
from pathlib import Path

from atlas_connector_sdk.aip import validate_batch, validate_example_stream
from atlas_connector_sdk.configuration import source_compatibility, validate_configuration
from atlas_connector_sdk.contracts import strict_json, validate_manifest


def asset_from_source(record):
    return {
        "external_id": f"vm/{record['id']}",
        "object_class": "labvm.vm",
        "name": record["display_name"],
        "facts": [{
            "key": "labvm.cpu_count",
            "value_type": "integer",
            "class": "configuration",
            "cardinality": "single",
            "value": record["cpus"],
        }],
    }


manifest = validate_manifest(strict_json(Path("manifest.json").read_bytes()))
config = {"endpoint": "https://inventory.example.test"}
safe_config = validate_configuration(manifest, config, configured_fields=["token"])
assert safe_config == config

batch = strict_json(Path("observations.json").read_bytes())
completion = strict_json(Path("completion.json").read_bytes())
assert source_compatibility(manifest, batch["source"]["version"]) == "untested"
validate_batch(batch, manifest)
validate_batch(completion, manifest)

expected = asset_from_source({"id": 1042, "display_name": "lab-web", "cpus": 2})
complete = validate_example_stream([batch, completion], manifest)
assert complete["assets"] == [expected]

partial_completion = deepcopy(completion)
partial_completion["completeness"] = "partial"
partial_completion["warnings"] = [{"code": "permission_limited", "domain": "assets"}]
partial = validate_example_stream([batch, partial_completion], manifest)
assert partial["assets"] == [expected]

print("Validated the manifest, configuration, and complete and partial fixtures.")
```

Both outcomes contain the observed VM. Only the complete outcome claims that
the requested scope was fully enumerated. Validation runs offline. Running a
connector in Atlas requires a runtime implementation, a packaged release,
and independent qualification and trust checks. [Developer guide](getting-started.md)
