# Contributing to Turquaz Resurrected

İbrahim Uslu maintains this repository. Issues and pull requests are
welcome, in Turkish or English.

## AI assistance is part of development

Development of Turquaz Resurrected uses AI coding assistants, including
Cursor and Claude. That includes parts of the Docker build, the
packaging fixes, and this documentation.

AI output is not self-approving. The maintainer decides what is merged.
If you use an assistant to prepare a change, read the diff yourself
before you open the pull request, and say in the pull request that an
assistant was used. Do not present generated text as a quotation from an
original author, and do not delete an original copyright header because
a tool suggested a cleanup.

The original program remains the work of the people named in
[NOTICE](NOTICE) and in the CVS history.

## License of contributions

By opening a pull request you agree that your contribution is released
under the GNU General Public License version 3, the license in
[LICENSE](LICENSE).

Do not relicense or rewrite the headers in the original Java sources.
Those files say "GPL version 2 or any later version" and that grant is
why this tree can be distributed under GPLv3. Leave the authors' names
in the files.

## What a change should be

The `main` branch is the original application plus the build that
packages it. A good change is one of:

- a fix in the build so a package actually starts
- a repair of a screen or report that fails on the modern SWT and JRE
- a test that can run without a GİB account or a commercial integrator
- documentation that matches what the build does

A rewrite of the product (new UI, new server, new database) is a
separate discussion. Please open an issue before starting one.

## Building

Docker is the supported build.

```bash
docker build -t turquaz-legacy-build docker/
docker run --rm -v "$PWD":/src:ro -v "$PWD/dist":/out \
    -e TARGETS=linux \
    turquaz-legacy-build
```

`TARGETS` accepts `linux`, `linux-aarch64`, `windows`, `macos`, and
`macos-aarch64`. GitHub Actions builds all five on `main`.

The Java sources are encoded as ISO-8859-9 (Latin-5). `javac` is invoked
with `-encoding ISO-8859-9`. A new `.java` file saved as UTF-8 will
compile Turkish letters into the wrong characters. Either save the file
as ISO-8859-9 or write non-ASCII text as `\uXXXX` escapes.

`docker/build.sh` copies the modules into a work directory and then
patches that copy. If you change a `.java` file, check whether a `sed`
or Python step in `build.sh` also edits the same lines. A patch that
no longer matches fails silently or misses the fix.

## Secrets

Do not commit passwords, API keys, integrator tokens, GİB credentials,
or a filled-in `einvoice.properties`. The historical `releases/` trees
contain the original demo configuration (the seeded `admin` user). Do
not add live customer data, and do not add credentials for a real
taxpayer.

e-Arşiv work belongs on the open integration pull request until the
HTTP calls match the integrator's published API and a test double covers
them. Do not point `main` at a live integrator by default.

## Tests

There is no JUnit suite in the packaged application. If you add a test,
it has to run in CI without a display, a database server, or network
access to GİB. The packaging workflow is not a substitute for that: it
only checks that the archives were produced.

## Reporting a bug

Say which package or commit you ran, the operating system, and the
traceback from the terminal (`./turquaz.sh` prints to the terminal).
A screenshot of the SWT window helps. Please do not include a database
file that contains real invoices.
