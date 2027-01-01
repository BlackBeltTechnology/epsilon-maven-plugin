# AGENTS.md — `src/main/java/hu/blackbelt/epsilon/maven/plugin/execute`

Maven mojo `execute` and its parameter classes: the abstract base mojo, one program class per Epsilon language (EOL, ECL, EGL, EGX, ETL, EML, EVL), and the model-definition classes for EMF, XML, plain XML and Excel.

| File | Purpose |
| --- | --- |
| `AbstractEpsilonMojo.java` | Base mojo `AbstractEpsilonMojo`: Maven parameters for project, repository, model lists. Field `log` wraps `getLog()` in `MavenLog`. Static block redirects `System.out` and `System.err` to SLF4J for every subclass. |
| `Ecl.java` | `Ecl` extends `Eol`. Adds `exportMatchTrace` and `useMatchTrace`, both annotated `defaultValue = "matchTrace"`; the Java fields have no initializer. |
| `Egl.java` | `Egl` extends `Eol`. Adds `outputRoot`, annotated `defaultValue = "${project.basedir}/target/generated-sources"`; the Java field has no initializer. |
| `Egx.java` | `Egx` extends `Egl`. Builds `EgxExecutionContext` with `outputRoot` and `source`. No parameters of its own. |
| `EmfModel.java` | `EmfModel` (Lombok `@Data`). Parameters `emf`, `name`, `uriMap`, and more. `toModelContext` builds `EmfModelContext`. `storeOnDisposal`, `expand` and `validateModel` are annotated `defaultValue="true"`, but the Java field defaults are `false`. |
| `Eml.java` | `Eml` extends `Etl`. Adds `useMatchTrace`, annotated `defaultValue = "matchTrace"`; the Java field has no initializer. |
| `Eol.java` | Base program class `Eol`: required `source`, `parameters` list. `toExecutionContext` builds `EolExecutionContext`. Subclasses override it. |
| `EolProgramParameter.java` | Name/value pair `name` and `value` for a program parameter. |
| `Etl.java` | `Etl` extends `Eol`. `exportTransformationTrace` is required by the annotation. |
| `Evl.java` | `Evl` extends `Eol`. Lists `expectedErrors` and `expectedWarnings` go into `EvlExecutionContext`. |
| `ExcelModel.java` | `ExcelModel` (`@Data`). `toModelContext` builds `ExcelModelContext` and does not pass `platformAlias`. `toString` has no comma after the `excel` field. |
| `ExecuteEpsilonMojo.java` | `@Mojo` `execute`: runs each `eolPrograms` entry in one `ExecutionContext`, then `commit()`. `injectedContexts` use `forName().newInstance()`; class-not-found, instantiation and access errors are only logged as `warn`, constructor exceptions propagate. Execution errors throw `MojoExecutionException`. `sourceDirectory` is never read. |
| `InjectedContext.java` | Lombok accessors for `name` and `class`, the injected-context declaration. |
| `PlainXmlModel.java` | `PlainXmlModel` (`@Data`). Builds `PlainXmlModelContext`. No `uriMap`, `expand`, `validateModel` or `referenceUri`. |
| `ProfilingExecutionListener.java` | Epsilon `IExecutionListener` that starts and stops `Profiler` per AST node. `finishedExecutingWithException` has an empty body: no `Profiler.INSTANCE.stop` call on that path. |
| `URIConverterMapEntry.java` | Lombok `@Data` pair `logicalURI` and `physicalURI`. Used to build `uriConverterMap` in the model classes. |
| `XmlModel.java` | `XmlModel` (`@Data`). Builds `XmlModelContext`, with `xsd` and `uriMap`. Its `toString` begins `EmfModel{`. `storeOnDisposal`, `expand` and `validateModel` have the same default mismatch as `EmfModel`. |
