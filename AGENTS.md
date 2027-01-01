# epsilon-maven-plugin - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/epsilon-maven-plugin
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 11
**Build System:** Maven 3.8.x with Maven Wrapper (./mvnw)

1. A Maven plugin that integrates Eclipse Epsilon model transformation scripts into Maven builds
2. Provides three Maven goals: `execute` (POM-configured transformations), `executeConfiguration` (XML-file-configured transformations), and `parseHutn` (HUTN-to-EMF model parsing)
3. Supports multiple model types: EMF models, XML models, plain XML models, and Excel spreadsheets
4. Resolves Maven artifacts as model/metamodel resources via a custom `mvn:` URI scheme handler
5. Part of the BlackBelt/JUDO ecosystem, used to run Epsilon EOL/ETL/EML/ECL/EVL/EGL/EGX scripts during the `generate-resources` build phase

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
epsilon-maven-plugin/
├── pom.xml                          # Single-module Maven plugin POM
├── .mvn/                            # Maven wrapper config (Xms1024m, Xmx2048m)
├── src/
│   └── main/
│       ├── java/hu/blackbelt/epsilon/maven/plugin/
│       │   ├── execute/             # Direct POM-configured execution goal
│       │   ├── executeConfiguration/# XML config-file-based execution goal
│       │   ├── parsehutn/           # HUTN parsing goal
│       │   ├── MavenLog.java        # SLF4J Logger adapter for Maven logging
│       │   └── MavenURIHandler.java # mvn:* URI scheme resolver via Aether
│       ├── bindings/                # JAXB binding customizations
│       └── resources/
│           └── epsilon_plugin_v1.xsd# XML Schema for configuration files
├── .github/
│   └── workflows/                   # CI/CD: build, release, merge automation
├── CONTRIBUTING.md                  # Contribution guide
├── RELEASE-NOTES.md                 # Version changelog
└── logback-test.xml                 # Test logging configuration
```

## Core Modules

This is a single-module project. The source code is organized into three functional packages:

### Maven Goals

| Package | Goal Name | Class | Purpose |
|---------|-----------|-------|---------|
| `execute/` | `epsilon:execute` | `ExecuteEpsilonMojo` | Execute Epsilon programs configured directly in the POM |
| `executeConfiguration/` | `epsilon:executeConfiguration` | `ExecuteEpsilonXmlConfigurationMojo` | Execute Epsilon programs from external XML config files |
| `parsehutn/` | `epsilon:parseHutn` | `ParseHutnMojo` | Parse HUTN files into EMF models |

### Shared Infrastructure

| Class | Purpose |
|-------|---------|
| `AbstractEpsilonMojo` | Base Mojo with shared parameters: model lists, metamodels, Maven repository system |
| `MavenURIHandler` | Resolves `mvn:groupId:artifactId:version` URIs to local files via Aether |
| `MavenLog` | Bridges Maven's logging system to SLF4J for the Epsilon runtime |

### Model Types

| Class | Purpose |
|-------|---------|
| `EmfModel` | EMF model configuration with validation, caching, URI mapping |
| `XmlModel` | XML model with XSD schema support |
| `PlainXmlModel` | Plain XML model without schema |
| `ExcelModel` | Excel spreadsheet model |

All model classes are Lombok `@Data` POJOs with Maven `@Parameter` annotations and a `toModelContext()` method that converts to the runtime representation.

### Epsilon Program Types

| Class | Language | Purpose |
|-------|----------|---------|
| `Eol` | EOL | Epsilon Object Language — general-purpose scripting |
| `Etl` | ETL | Model-to-model transformation |
| `Eml` | EML | Model merging |
| `Ecl` | ECL | Model comparison |
| `Evl` | EVL | Model validation |
| `Egl` | EGL | Template-based code generation |
| `Egx` | EGX | EGL coordination (rule-based generation) |

## Technology Stack

### Core Technologies
- **Eclipse Epsilon 1.5.1** — Model management language framework (EOL, ETL, EML, ECL, EVL, EGL, EGX)
- **hu.blackbelt.epsilon:epsilon-runtime-execution** — BlackBelt's Epsilon runtime abstraction (ExecutionContext builder pattern)
- **Eclipse EMF (Ecore XMI 2.12/2.16)** — Eclipse Modeling Framework for model representation
- **Apache Maven Plugin API 3.6.3** — Maven plugin development framework
- **Maven Aether** — Artifact resolution for `mvn:` URI scheme
- **JAXB (Jakarta XML Bind 2.3.3)** — XML binding for configuration file parsing

### Utilities
- **Lombok 1.18.34** — Boilerplate reduction (`@Data`, `@Builder`)
- **Guava** — Collection utilities (Lists, Maps, ImmutableList)
- **SysOutOverSLF4J** — Redirects System.out/err to SLF4J

### Build & Quality
- **Maven Wrapper** — Bundled Maven distribution
- **maven-plugin-plugin 3.8.2** — Plugin descriptor and HelpMojo generation
- **jaxb2-maven-plugin 2.4** — Code generation from `epsilon_plugin_v1.xsd`
- **JaCoCo 0.8.12** — Code coverage
- **Surefire 3.5.1** — Test runner with `--add-opens` for Java module system
- **flatten-maven-plugin 1.2.7** — CI-friendly `${revision}` version resolution

## Build Commands

```bash
# Full build and install to local repository
./mvnw clean install

# Run tests only
./mvnw clean test

# Build with JaCoCo code coverage report
./mvnw clean verify

# Debug logging
./mvnw -X clean verify
```

> **Note:** JVM is configured with `-Xms1024m -Xmx2048m` via `.mvn/jvm.config`.

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `modules` | Active by default unless `-DskipModules=true` |
| `sign-artifacts` | Sign artifacts using `sign-maven-plugin` |
| `release-central` | Deploy to Maven Central via Sonatype OSSRH |
| `release-judong` | Deploy to Judo Technology Nexus |
| `generate-github-asciidoc-diagrams` | Generate documentation diagrams with AsciidoctorJ |
| `update-source-code-license` | Update EPL-2.0 license headers in source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Single-module Maven POM with `${revision}` CI-friendly versioning |
| `.mvn/jvm.config` | JVM memory settings: `-Xms1024m -Xmx2048m` |
| `.mvn/wrapper/` | Maven wrapper distribution |
| `src/main/resources/epsilon_plugin_v1.xsd` | XML Schema for `executeConfiguration` goal's config files |
| `src/main/bindings/SkipElementProperties.xjc` | JAXB binding customizations for XSD code generation |
| `logback-test.xml` | SLF4J/Logback logging config for test execution |

## Development Environment

**Required:**
- Java 11 JDK (Zulu JDK recommended)
- Maven 3.8.x (or use bundled `./mvnw`)

**Build generates:**
- JAXB classes from `epsilon_plugin_v1.xsd` during `generate-resources` phase
- Delombok'd sources in `target/delombok` for Javadoc generation
- Plugin descriptor in `META-INF/maven/plugin.xml`

## Git Workflow

- **Main Branch:** `develop`
- **Release Branch:** `master` (contains latest stable release)
- **Versioning:** `${revision}` property (currently `1.2.1-SNAPSHOT`), resolved by `flatten-maven-plugin`
- **Branch naming:** `feature/JNG-xxx_summary`, `bugfix/JNG-xxx_summary`, `release/X.Y.Z`
- **Rule:** Every commit must reference a JIRA ticket (`JNG-xxx`)
- **CI/CD:** GitHub Actions — automated build, release PR creation, Nexus deployment

## Important Notes

1. All three Mojo `execute()` methods are `synchronized` for thread safety
2. The `executeConfiguration` goal uses JAXB to unmarshal XML config files against `epsilon_plugin_v1.xsd` — JAXB classes are generated at build time and won't exist until after `mvn generate-resources`
3. The `MavenURIHandler` resolves `mvn:groupId:artifactId:version` URIs by delegating to Maven Aether for artifact resolution, then using the local filesystem for I/O
4. All Epsilon program wrappers (Eol, Etl, etc.) and model types follow the same pattern: Maven `@Parameter`-annotated POJOs with a `toExecutionContext()` or `toModelContext()` conversion method
5. The `executeConfiguration` package mirrors the `execute` package structure but wraps JAXB-generated types instead of Maven parameter types
6. Source files carry EPL-2.0 license headers managed by the `update-source-code-license` Maven profile
7. No unit tests currently exist in `src/test/`, though Surefire and JaCoCo are fully configured
8. The Epsilon runtime dependency uses a custom BlackBelt build version (`2.8.0.20251022_112123_14c440b1_develop`), not a standard Maven Central release

## Related Documentation

- [CONTRIBUTING.md](CONTRIBUTING.md) — Development setup, architecture overview, submission guidelines
- [.github/CIFLOW.md](.github/CIFLOW.md) — CI/CD pipeline details, branching strategy, versioning policy
- [RELEASE-NOTES.md](RELEASE-NOTES.md) — Version changelog

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

Which files need a row: files in a directory that has an `AGENTS.md`. Files in the repository root need none, and files
in an existing directory without an `AGENTS.md` need none until it gets one; never add them to this file. A new source
directory gets its own `AGENTS.md`. Without the `kb_*` tools, search with `rg` and read the files directly.

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a deleted file that still
has a row, and in `src/` also a new file without a row, a new directory without an `AGENTS.md`, and a new row that
names a missing file. It does not ask for changes to `pom.xml` rows. With `--mode warn` in the workflow it only reports, with `--mode fail` it fails the pull request.
Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop` (`origin/master` in a repository
without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
