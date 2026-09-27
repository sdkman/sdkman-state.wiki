# Well-formed SDK Archives

SDKMAN! makes some assumptions about the shape of the archives you publish. This
lets us install them reliably on any machine without custom per-vendor logic. The
conventions below were popularised by the earliest JDK distributions and have
become the unspoken standard for SDK archives; most build tools already package
their distributables this way.

## The rules

- The archive contains a **single base directory**, conventionally named
  `${candidate}-${version}` (e.g. Kotlin 1.8.0 unpacks to `kotlin-1.8.0/`).
- Beneath that base directory sits the whole distribution. A **`bin/` directory
  is the only mandatory one**; others (`lib/`, `etc/`, and so on) are optional.
- The `bin/` directory holds the executables and scripts that go on the user's
  `PATH`. On UNIX they must carry the executable bit. Windows `.bat` files may sit
  alongside them (ignored on UNIX, as UNIX scripts are ignored on Windows).
- The whole tree is packaged as a **`.zip`** archive.
- The archive is conventionally named `${candidate}-${version}.zip`
  (e.g. `kotlin-1.8.0.zip`). For platform-specific builds, include the target in
  the name (e.g. `java-17.0.15-linux-aarch64.tar.gz`).

## Example layout

```
kotlin-1.8.0/               <-- base folder named ${candidate}-${version}
    bin/                    <-- mandatory directory
        kotlin              <-- UNIX script, executable bit set
        kotlin.bat          <-- Windows batch file
        kotlinc
        kotlinc.bat
    lib/                    <-- jar content omitted for brevity
    build.txt
    license
```

Zipped up, this is published as `kotlin-1.8.0.zip`.

## Universal vs platform-specific

Most SDKs ship as **universal** binaries: a single archive that runs everywhere,
typically Bash or batch scripts wrapping a Java process (the Kotlin example
above). Publish these once with `platform: UNIVERSAL`.

Some vendors, especially those shipping native GraalVM binaries, publish
**platform-specific** archives compiled per OS and architecture. These start
faster and avoid JVM cold-start, which suits frequently-invoked CLI tools. In
that case, publish one archive per target platform.

Universal and platform-specific are **mutually exclusive for a given version**:
if you publish targeted platforms for a version, you cannot also publish a
`UNIVERSAL` binary for that same version.

For the exact platform identifiers, see the
[Platform and Distribution Reference](https://github.com/sdkman/sdkman-state/wiki/Platform-and-Distribution-Reference).
