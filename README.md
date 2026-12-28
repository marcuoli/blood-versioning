# blood-versioning

Parse calendar-based application versions and immutable release tags.
Resolve injected and embedded metadata without reading Git or changing files.

```blood
let .Some(info) = versioning.resolve(versioning.Info {}, versioning.Info {}) else { return }
std.sys.Stdio.write_out(info.version)?
```

Use valid for CORE+YYYYMMDD.PR and CORE-snapshot+YYYYMMDD.PR.
Use tag for releases and parse_tag for v-prefixed and legacy build/ tags.
A missing version resolves to 0.0.0+unknown. Invalid dates, noncanonical
numbers, conflicting commits and incomplete counter identities are rejected.

Metadata validation cannot establish provenance. The caller must verify
build receipts and own release allocation, Git operations and counter storage.
Do not derive application versions from dependency versions.

## Build and test

Tested with [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25).
Blood is pre-alpha. Review UPGRADE.md and api-diff.txt for each new compiler
and verify checksums before installing it. Keep the previous compiler until
the new one passes checks, VM tests and native tests.

    blood check
    blood lint
    blood test --engine vm
    blood test

To consume it locally, include this directory and your application in the
same workspace.blood. For siblings add this entry to the application's deps.

```blood
Dep { name: "versioning", source: .Path { path: "../blood-versioning" } }
```

See [SECURITY.md](SECURITY.md) for private reporting and [LICENSE](LICENSE)
for the Universal Permissive License 1.0.
