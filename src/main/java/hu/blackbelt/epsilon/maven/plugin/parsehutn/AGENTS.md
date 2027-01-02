# AGENTS.md — `src/main/java/hu/blackbelt/epsilon/maven/plugin/parsehutn`

Maven goal `parseHutn`, which parses a HUTN file into a model. It is the only file in this folder.

| File | Purpose |
| --- | --- |
| `ParseHutnMojo.java` | Goal `parseHutn`, default phase GENERATE_RESOURCES, extends `AbstractEpsilonMojo`. `createEmfModel()` is a protected test seam returning `new EmfModel()`, but nothing calls it, so stubbing it changes nothing. `execute()` catches every exception and only logs it as `Could parse HUTN:` (a typo for "Could not"), so the build does not fail. Context output goes to `System.out` and `System.err`. |
