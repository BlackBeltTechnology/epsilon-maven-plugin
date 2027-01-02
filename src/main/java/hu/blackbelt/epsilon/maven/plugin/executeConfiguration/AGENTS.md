# AGENTS.md — `src/main/java/hu/blackbelt/epsilon/maven/plugin/executeConfiguration`

Maven goal `executeConfiguration` and its wrappers. Wrapper classes map XSD program and model types (`EclType`, `EmfModelType`, `XmlModelType`, ...) to runtime contexts with `toExecutionContext()` or `toModelContext()`. `ConfigurationType` and `EolProgramsType` have no wrapper.

| File | Purpose |
| --- | --- |
| `Ecl.java` | Wraps `EclType`. `toExecutionContext()` builds `EclExecutionContext` with `exportMatchTrace`, `useMatchTrace` and `parameters`. `source` goes through `URI.create`, so a null source throws. |
| `Egl.java` | Wraps `EglType`. `toExecutionContext()` builds `EglExecutionContext` with `outputRoot` and `parameters`. `source` goes through `URI.create`. |
| `Egx.java` | Wraps `EgxType`. `toExecutionContext()` builds `EgxExecutionContext` with `parameters` and `source`. Not reached from the mojo: XSD `EgxType` extends `EglType` and the mojo tests `instanceof EglType` first, so `Egx` entries run through `Egl`. |
| `EmfModel.java` | Wraps `EmfModelType`. `toModelContext()` builds `EmfModelContext`. `cached`, `expand`, `readOnLoad`, `storeOnDisposal` and `validateModel` default to `true` when unset. Entries from `getUriMap()` become `uriConverterMap`. |
| `Eml.java` | Wraps `EmlType`. `toExecutionContext()` builds `EmlExecutionContext` with `useMatchTrace` and `parameters`. |
| `Eol.java` | Wraps `EolType`, the fallback for programs that are not ECL, EGL, EGX, EML, ETL or EVL. `toExecutionContext()` builds `EolExecutionContext`. `parameters` becomes an empty list when unset. |
| `Etl.java` | Wraps `EtlType`. `toExecutionContext()` builds `EtlExecutionContext` with `exportTransformationTrace`, `parameters` and `source`. |
| `Evl.java` | Wraps `EvlType`. `toExecutionContext()` builds `EvlExecutionContext` with `expectedErrors` and `expectedWarnings`, which are `null` when unset. |
| `ExcelModel.java` | Wraps `ExcelModelType`. `toModelContext()` builds a context with `excel`, `excelConfiguration`, `spreadSheetPassword`, `cached`, `readOnLoad` and `storeOnDisposal`. It sets no `expand`. |
| `ExecuteEpsilonXmlConfigurationMojo.java` | Goal `executeConfiguration`, default phase GENERATE_RESOURCES. Resolves `configurationArtifacts` as URIs or wildcards under `sourceDirectory`, unmarshals each file with JAXB and runs the EOL programs in order. `getMetaModels()` is used with no null check, but the XSD makes `metaModels` optional. |
| `PlainXmlModel.java` | Wraps `PlainXmlModelType`. `toModelContext()` builds a context with `xml`, `aliases`, `cached`, `name`, `readOnLoad` and `storeOnDisposal`. It has no `expand`. |
| `XmlModel.java` | Wraps `XmlModelType`. `toModelContext()` builds an `XmlModelContext` (returned as `EmfModelContext`) via `xmlModelContextBuilder()` with `xml`, `xsd`, `expand` and `uriConverterMap`. It has no `validateModel`. |
