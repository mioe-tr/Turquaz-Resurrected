# Turquaz Standalone — build environment

This image compiles the original Turquaz 0.8 sources and packs them for
Linux, Windows, and macOS. The application code is not rewritten here.
`build.sh` copies the five modules into a work directory, applies the
small runtime patches, and swaps the libraries that cannot start on a
current JVM.

The image is the supported way to build. GitHub Actions uses the same
`Dockerfile` and `build.sh`.

## Build

From the repository root:

```bash
docker build -t turquaz-legacy-build docker/
docker run --rm \
    -v "$PWD":/src:ro \
    -v "$PWD/dist":/out \
    turquaz-legacy-build
```

Output (each archive contains a Temurin 17 JRE):

```text
dist/turquaz-standalone-resurrected-linux.tar.gz
dist/turquaz-standalone-resurrected-linux-aarch64.tar.gz
dist/turquaz-standalone-resurrected-windows.zip
dist/turquaz-standalone-resurrected-macos.tar.gz
dist/turquaz-standalone-resurrected-macos-aarch64.tar.gz
```

Unpack and run `./turquaz.sh` or `turquaz.bat`. A system Java install is
not required.

## Configuration

```bash
docker run --rm -v "$PWD":/src:ro -v "$PWD/dist":/out \
    -e TARGETS=linux,windows \
    -e SWT_VERSION=3.131.0 \
    -e ENCODING=ISO-8859-9 \
    turquaz-legacy-build
```

| Variable | Default | Meaning |
|----------|---------|---------|
| `TARGETS` | `linux,linux-aarch64,windows,macos,macos-aarch64` | Archives to produce |
| `SWT_VERSION` | `3.131.0` | Eclipse SWT from Maven Central |
| `ENCODING` | `ISO-8859-9` | Source encoding (Turkish Latin-5) |
| `JFACE_VERSION` | `3.14.0` | Last JFace line that still has the old content-assist types |
| `JRE_RELEASE` | `17.0.13_11` | Temurin JRE bundled into each archive |

If an SWT, JFace, or JRE download fails, the script exits non-zero and
does not emit that platform's archive.

## What the script does

1. Copies `TurquazCommon`, `TurquazServer`, `TurquazBusinessLogic`,
   `TurquazStandAlone`, and `TurquazClient` into a temporary directory.
2. Deletes leftover `turquaz-*.jar` binaries so `javac` cannot bind the
   2005 class files.
3. Compiles with JDK 8 (`-source 8 -target 8 -encoding ISO-8859-9`).
   JDK 8 is required because `javax.rmi` was removed from later JDKs.
4. Copies properties, Hibernate mappings, and images onto the class path.
5. Runs the original Ant build to produce `run.jar` and the module jars.
6. Replaces Hibernate 3.0.3 with 3.6.10 and HSQLDB 1.7.3 with 2.7.2.
   Hibernate 3.0.3 tries to download its DTD and fails on a current JVM.
7. For each target, downloads SWT 3.131, JFace 3.14 and the Eclipse
   Platform 4.8 bundles those jars need, strips JAR signatures (a signed
   SWT jar plus an unsigned stub in the same package throws
   `SecurityException`), and adds the precompiled `TableTree` /
   `TableTreeItem` stubs from `docker/stubs/`.
8. Downloads a Temurin 17 JRE for that OS and architecture and writes
   `turquaz.sh` or `turquaz.bat` so it uses `jre/bin/java`.

Patches applied only to the copy (the committed sources stay as imported):

| File | Change |
|------|--------|
| `Starter.java` | Class loader parent is the system loader, so `java.sql` is visible |
| `IconSource.java` | Loads `gfx/` with its own class loader |
| `EngConfiguration.java` | Config path uses `/`, which Windows and Unix both accept |
| `EngUIEntryFrameStandalone.java` | `java.util.Base64` instead of an Eclipse internal class |
| `EngDALSessionFactory.java` | HSQLDB memory tables, schema update, then `SeedRunner` |
| `EngBLServer.java` | Permission checks forced true so menus are visible without a permission seed |
| `*.hbm.xml` | Mapping DTD 2.0 public id changed to 3.0 |

`SeedRunner` loads `Turquaz/database/turquaz-08beta4.script` (the chart
of accounts from the original Windows installer) and `docker/turquaz-views.sql`.

## Known limits

- The permission bypass is a demo shortcut. It is not role-based access.
- JasperReports, iText 1.02b, and POI 2.x are still the 2005 jars.
- `log4j-1.2.8.jar` is still on the class path.
- The build does not open the SWT window. A successful Docker run means
  the archives exist and each one contains a JRE.
- PostgreSQL connection files exist in the old config tree. The package
  this script writes uses embedded HSQLDB.

## Layout

Standalone mode calls business logic in-process through
`ServiceCallerStandalone`. The client/server edition used
`ServiceCallerInternet` and a servlet. This image packages standalone.

## License

The original sources are GPL version 2 or later. This build tooling is
distributed under GPL version 3, which that grant allows. See
[NOTICE](../NOTICE) in the repository root. Original copyright headers
are not modified by the image build except for the runtime patches
listed above, and those patches are applied to the copy in the
container, not committed back over the authors' files.
