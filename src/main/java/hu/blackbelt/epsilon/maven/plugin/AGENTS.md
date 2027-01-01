# AGENTS.md — `src/main/java/hu/blackbelt/epsilon/maven/plugin`

Plugin support classes: the Maven-backed EMF `URIHandler` for `mvn:` URIs and the SLF4J-to-Maven log adapter.

| File | Purpose |
| --- | --- |
| `MavenLog.java` | Class `MavenLog` implements SLF4J `Logger` over Maven `Log`. `trace(String)` and the other `String` trace overloads are empty, so those calls are dropped. `trace(CharSequence)` forwards to debug. Formatted methods use `String.format`, not `{}`. `determinateLogLevel` maps the Maven log level to `LogLevel`. |
| `MavenURIHandler.java` | Lombok `@Builder` class `MavenURIHandler` extends `URIHandlerImpl`. Handles `mvn:` URIs by resolving the artifact with `RepositorySystem` and delegating to a filesystem handler. Writes go to the resolved artifact file. `getDelegatedURIHandler` initializes without synchronization. Has a commented-out `exists` check in `canHandle`. |
