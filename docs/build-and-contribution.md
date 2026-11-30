# SDK build and contribution

This guide covers the SDK source, tests, and wheel. For connector bundle
publication, release evidence, and Official Catalogue operations, use the
[Atlas Connectors publication guide](https://github.com/benchristian88/atlas-connectors/blob/main/docs/maintainers/publication.md).

## Validate a change

Use Python 3.12 to match CI. In a virtual environment, run from the SDK
repository root.

```bash
python -m pip install '.[validation]' pytest==8.4.1
python -m pytest -q
git diff --check
```

The test suite checks schema identity and bytes, Manifest 1.1 derivation,
strict JSON, SemVer bounds, configuration and secret handling, source
qualification classification, and Manifest validation. If you change a
documentation example, run it with the installed SDK and check its links.
See the [existing tests](../tests/test_contracts.py) and [CI workflow](../.github/workflows/ci.yml).

## Build a reproducible SDK wheel

Build from the same clean checkout with the pinned tools. The build script
uses `python -m build --wheel --no-isolation` and sets
`SOURCE_DATE_EPOCH=315532800`. CI uses `build==1.3.0` and installs the
backend at the declared pins. [Package metadata](../pyproject.toml)

```bash
python -m pip install build==1.3.0 setuptools==80.9.0 wheel==0.45.1
build_root="$(mktemp -d)"
python tools/build.py --outdir "$build_root/a"
python tools/build.py --outdir "$build_root/b"
wheel=atlas_connector_sdk-1.1.0-py3-none-any.whl
cmp "$build_root/a/$wheel" "$build_root/b/$wheel"
shasum -a 256 "$build_root/a/$wheel" "$build_root/b/$wheel"
```

Use fresh output directories. Compare the bytes and record the matching
SHA-256 before staging a wheel for consumers. Repeated local builds verify
reproducibility for those inputs. Publication and remote provenance require
separate evidence. See the [build script](../tools/build.py).

## Evolve the schemas

- Preserve the shipped schema bytes and `$id` values for AIP 1.0 and
  Manifest 1.0. Keep existing versions supported and review future changes
  as explicitly versioned contracts.
- Manifest 1.1 is an additive extension derived from Manifest 1.0. The
  evolution script writes the 1.1 schema. Use the test suite to compare its
  output with the bundled schema without writing it. [Evolution script](../tools/evolve_manifest.py)
- The SDK pins the SHA-256 of every bundled schema. `schema_bytes` verifies
  the bytes when loading a schema. Review schema identity, digest, validator
  behaviour, and consumer compatibility together when introducing a new
  contract version. [Digest pins](../src/atlas_connector_sdk/contracts.py)

## Consumer distribution

Atlas Impact (`atlas`) and `atlas-connectors` consume the **same exact SDK
wheel**, pinned to the same SDK version and SHA-256. Stage the verified wheel
for both consumers and install it using each consumer's hash-checked
requirements. When updating the SDK, verify that both pins resolve to that
artifact. The SDK repository remains the canonical schema source. The pinned
wheel gives both consumers an immutable distribution input.

A change to connector publication or Catalogue state follows its own process.
See the [Atlas Connectors documentation](https://github.com/benchristian88/atlas-connectors/blob/main/docs/README.md).
