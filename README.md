# version-range-cache-fix

## Feature exercised

Maven 3.10.2 fixed a bug where `VersionRangeRestriction` objects were
cached and reused across different transitive dependency paths, causing
the resolver to compute the wrong version-range intersection and select
an incorrect resolved version.

## Maven version that introduced the fix

**3.10.2** — fix applied to the `VersionRangeRestriction` caching
logic inside Maven's dependency resolver. Any Mend scan that invokes
Maven < 3.10.2 may report `commons-lang3:3.17.0` instead of the
correct `commons-lang3:3.13.0`.

## Probe shape

Three-module Maven project (root aggregator + two library modules):

```
root (com.example.mend.probes:version-range-cache-fix:1.0.0)
  direct deps
  ├── lib-a (1.0-SNAPSHOT, local)
  │     └── org.apache.commons:commons-lang3:[3.0,4.0)   (compile)
  └── lib-b (1.0-SNAPSHOT, local)
        └── org.apache.commons:commons-lang3:[3.12,3.14) (compile)
```

Both `lib-a` and `lib-b` are child modules declared in the root POM.
Root declares compile dependencies on both so their transitive
version-range constraints are visible in a single resolution context.

## Expected resolved versions

| Artifact | Declared range | Path |
|---|---|---|
| `commons-lang3` | `[3.0,4.0)` | root → lib-a |
| `commons-lang3` | `[3.12,3.14)` | root → lib-b |

Range intersection: `[3.0,4.0) ∩ [3.12,3.14)` = **`[3.12,3.14)`**

Highest version of `commons-lang3` available in `[3.12,3.14)`:
**`3.13.0`** (versions 3.12.0 and 3.13.0 are in range; 3.14.0 is
excluded by the upper bound).

## Why pre-fix Maven selects the wrong version

Maven's range resolver accumulates per-path `VersionRangeRestriction`
objects and intersects them to find the allowed version window. The
3.10.2 bug:

1. Maven resolves the `lib-a` path first and computes restriction
   R1 = `[3.0,4.0)` for `commons-lang3`.
2. R1 is stored in the cache keyed by the range expression.
3. When Maven resolves the `lib-b` path, it should compute a fresh
   restriction R2 = `[3.12,3.14)`. Due to the caching bug it instead
   retrieves the cached R1 = `[3.0,4.0)`.
4. The accumulated intersection becomes `[3.0,4.0) ∩ [3.0,4.0)`
   = `[3.0,4.0)` instead of the correct `[3.0,4.0) ∩ [3.12,3.14)`
   = `[3.12,3.14)`.
5. Maven resolves to the highest version in `[3.0,4.0)` = **3.17.0**
   rather than the correct **3.13.0**.

## Expected dependency tree summary

- `lib-a:1.0-SNAPSHOT` — local, compile
- `lib-b:1.0-SNAPSHOT` — local, compile
- `commons-lang3:3.13.0` — registry (`org.apache.commons`), compile

`commons-lang3` appears **once** in the flat resolved tree at version
`3.13.0`. Both `lib-a` and `lib-b` reference it.

## Mend failure modes to watch

- **Wrong version 3.17.0** — Mend's UA is using Maven < 3.10.2.
  The range intersection is computed incorrectly.
- **Range string reported instead of resolved version** — Mend
  parsed the POM without running the Maven resolver; it cannot
  resolve version ranges statically.
- **commons-lang3 appears twice** — once per path, at different
  versions — indicates Mend is not deduplicating range-resolved
  artifacts across paths.
- **commons-lang3 absent** — resolver failed on SNAPSHOT inter-module
  deps and produced a partial tree.

## Real package coordinates used

| Coordinate | Registry |
|---|---|
| `org.apache.commons:commons-lang3:3.13.0` | Maven Central |
| `com.example.mend.probes:lib-a:1.0-SNAPSHOT` | local (this project) |
| `com.example.mend.probes:lib-b:1.0-SNAPSHOT` | local (this project) |

All versions are real Maven Central releases. No placeholders.

## Mend config

**Bucket A** — `java-maven` has no dynamic version detection from the
manifest. This probe ships `.whitesource` with `scanSettings.versioning`
pinning both `maven` and `java` to exact versions:

- `maven: "3.10.2"` — the specific version that introduced the fix
  under test. Pinning this ensures the scan uses the fixed resolver,
  making the expected tree (`commons-lang3:3.13.0`) reproducible.
- `java: "17.0.10"` — Java LTS toolchain compatible with the probe's
  `maven.compiler.source/target = 17`.

**Additional dimension — resolver-driven detection:** a
`whitesource.config` is included in the probe root with
`maven.resolveDependencies=true` and `maven.runPreStep=true` to ensure
the UA invokes the Maven resolver (not just POM parsing). Version range
resolution only happens when Maven is actually executed. Because
`whitesource.config` is present, `.whitesource` uses
`configMode: "LOCAL"`.

## Resolver knowledge note

The upstream Mend resolver file (`java-jvm.md`) was unavailable at
probe generation time (HTTP 404 on `raw.githubusercontent.com/
whitesource/unified-agent/integration/...`). Resolver behavior is
documented from Maven release notes and the Maven issue tracker only.
This probe should be treated as **exploratory** with respect to
Mend's specific resolver implementation details until the upstream
file can be consulted.
