# openflexo-buildplugin — Backlog

Features and evolutions of the build plugin and of the build infrastructure of the whole workspace. Known bugs go
to `KNOWN_DEFECTS.md` (identifiers `BUILD-D-<n>`), not here.

Identifiers are stable and never reused: `BUILD-F-<n>`. Reference them from commits and from other entries.

Status legend: `TODO` · `IN PROGRESS` · `BLOCKED` · `DONE` · `DEFERRED`.

---

## Modernization of the infrastructure

### BUILD-F-1 — Recent Java, recent Gradle, tracked third-party dependencies  ·  `IN PROGRESS`

**GitHub:** [openflexo-team/openflexo-buildplugin#1](https://github.com/openflexo-team/openflexo-buildplugin/issues/1)

**Problem.** The 3.0 workspace must build and run on recent Java (floor 17, checked on newer JDKs), on a recent
Gradle, with up-to-date third-party libraries and a way to see them drift. API breaks are accepted.

**Decisions (2026-10-19).** Bytecode floor Java 17 (`--release 17`), tested on 21 (LTS) and 25 as a canary.
Gradle 8.14.x everywhere first, then Gradle 9 as a separate step. Third-party versions are centralized as helpers
of `OpenFlexoConvention` (`guava()`, `jacksonDatabind()`, ...) with the versions in `OpenFlexoThirdParty`: one
version per library for the whole workspace, never written in a `build.gradle`.

**Done.**
- Phase 1: the 9 repositories that were behind are on Gradle 8.14.3; `options.release = 17`; `-PjavaVersion=<n>` runs
  the build and the tests on another JDK; `jcenter()` and the Groovy property syntax removed from this plugin and
  from `gradle-sablecc-plugin`.
- Baseline: compile and 96 test modules (connie to formod, TA included) give the same results on Java 17 and 25.
- Tier A, lot A1: Jackson 2.22.4, Guava 33.7.2-jre, Gson 2.14.0, HttpClient 4.5.14, one version each.
- Tier A, lot A2: commons-io 2.22, commons-lang3 3.21, commons-compress 1.28, commons-codec 1.23, commons-dbutils
  1.8.1, hsqldb 2.7.4, jgit 7.8, JUNG 2.1.1, Batik 1.19, slf4j 2.0.20. API changes met: JUNG 2.1 uses Guava
  `Function` (`TreeLayout.apply` instead of `transform`); HSQLDB 2.7 returns an unreadable generated-keys result
  set for an INSERT that gives its key (`SQLHelper.insert` now falls back on the primary key of the line).

**To do.**
- Tier B, lot B1 (cleanup): `javax.xml.ws.Holder` replaced by `AtomicReference` in `FlexoController` and the JAX-WS
  dependencies dropped from `flexo-ui`; unused JAXB declarations removed from `flexo-foundation`, `diana-core` and
  `formod-app`. Found while doing it: the real `javax` users are few and tied to a library that imposes them
  (docx4j for JAXB, Hibernate 5.2 for `javax.persistence`, Lyo for `javax.servlet`), so `javax` to `jakarta` moves
  to tier C with those libraries. Hibernate 5.2 and POI 3.17 still need JAXB at run time (declared in `jdbc-ta`
  and in the tests of `diana-palettes`). `pamela-spring-security-uc` is not part of the build (not in
  `pamela/settings.gradle`): delete or archive it.
- Tier C, docx: docx4j 6.1.2 to 17.3.3 (the single `docx4j` artifact stops at 6.1.2: now `docx4j-core` plus the JAXB
  reference implementation), JAXB on `jakarta.xml.bind` 4. API changes met: `RPrAbstract` is gone (`RPr` and
  `ParaRPr` have no common type any more; the TA only ever used `RPr`), `getStyleTree` and
  `getPropertyResolver().activateStyle` throw checked exceptions. `jdbc-ta` now declares the javax-only JAXB
  artifacts (`javax.xml.bind:jaxb-api`, `com.sun.xml.bind:jaxb-impl`): `jakarta.xml.bind-api` and `jaxb-runtime`
  hold the javax generation up to 2.x and the jakarta one from 3, so an application with both docx4j and Hibernate
  5.2 would otherwise resolve to the jakarta one. The 42 UI tests of `docx-ta-ui` (DOCX-D-1) were not run.
- Tier C, jdbc: Hibernate 5.2.10 to 6.6.59 (`org.hibernate.orm`), `javax.persistence` to `jakarta.persistence`. The TA
  builds the Hibernate mapping programmatically with internal classes, which changed a lot. What 6.x needs and 5.x
  did not (done in `HbnMetadataUtils.complete`, called before validating the metadata): resolve each `BasicValue`;
  a to-one association that references the identifier must reference the primary key, not name the property;
  every column of a table must be bound to a value; a property with nullable columns must be flagged optional.
  Also: `BootstrapContext` and the type configuration scope are created explicitly, `RootClass` needs an
  optimistic lock style, `hibernate.column_ordering_strategy=legacy`. The JAXB (javax) workaround and javassist
  declarations of `jdbc-ta` are gone. A test builder added a unique key to the wrong table (fixed). Hibernate 7
  is the next step if wanted (BUILD-F-5).
- Tier C, POI: 3.17 and 3.12 to 5.5.1 (`poi()`, `poiOoxml()`, `poiScratchpad()`), one version for the whole
  workspace (xlsx, pptx, diagram, diana-ppt-editor, diana-palettes). docx and odt do not use POI. API changes met:
  `getCellTypeEnum` and `getBorderXEnum` are now `getCellType` and `getBorderX`, `HSSFColor.X.index` is
  `HSSFColorPredefined.X.getIndex()`, `XSSFColor` takes an `IndexedColorMap`, `WorkbookFactory.create` no longer
  throws `InvalidFormatException`, the geometry paths are `PathIf`. The importer of binary `.ppt` slides of the
  diagram TA (`AbstractCreateDiagramFromPPTSlide`, 1300 lines) used the `org.apache.poi.hslf.model` classes,
  removed in POI 4: it now uses `HSLF*` (`HSLFShape`, `HSLFSlide`, ...), the `sl.usermodel.ShapeType` enum, the
  `EscherPropertyTypes` enum, text paragraphs and runs, and `getAnchor()` instead of the outline and logical anchor.
  Differences to check by eye on real slides: a rotated shape was matched on its outline, it is matched on its
  anchor now. `TestActions` only checks that the import runs (its assertion on the number of shapes is commented
  out), so it does not prove that the diagram is the same.
- JDK 25: the 96 test modules give the same results as on 17. The applications (formod and Flexo Maintainer) were
  started by hand on JDK 25: the first start died in the FML editor support (UI-D-3, fixed), which no headless test
  reaches. Lesson: a JDK change is validated by starting the applications, not only by the tests.
- Gradle 9 (9.8.2 in the `openflexo-dev` composite): the whole workspace configures, compiles and the SableCC
  grammars regenerate. What Gradle 9 removed and was replaced: the `Convention` API that carried the dependency helpers
  (they are closures of the extra properties now, set by `OpenFlexoBuild.exposeHelpers`; the helper `openflexo(name)` is
  `openflexoModule(name)` because it would hide the extension `openflexo`), `JavaPluginConvention`, `DslObject` and
  `ConfigureUtil` in `gradle-sablecc-plugin` (1.4.0), `mainClassName` (6 applications, now `application { mainClass }`),
  a module declared in a `settings.gradle` without a directory (`diagram-ta-test`). The Artifactory plugin 5.2.0 still
  loads (not upgraded); an upload was not tried. **Found on Jenkins on 2026-10-22, after the wrappers moved to Gradle 9:**
  the `uiTest` task, a `Test` created by hand, lost the classes and the classpath of the test source set that Gradle used to give
  it by a deprecated convention: it ran nothing (`NO-SOURCE`). `docx`, `owl`, `xlsx` and `ui-test` turned green because their UI
  tests had vanished from the results; `diana-1.7-ui-tests` and `gina-2.4-ui-test` turned red ("No test report files were found").
  Fixed in the build plugin 0.4, published again under the same number (`testClassesDirs` and `classpath` set from the `test`
  source set); with it `xlsx-ta-ui` runs its 3 tests again (the 3 known failures). Why the number is reused: only the 3.0 line
  consumes 0.4 and 36 of the 41 Gradle jobs of the 3.0 line run with `--refresh-dependencies`. The five others do not:
  `openflexo-buildplugin-3.0` (it builds the plugin) and the four jobs that run only `uiTest` (`diana-1.7-ui-tests`,
  `gina-2.4-ui-test`, `openflexo-emf-3.0-ui-test`, `openflexo-ui-3.0-ui-test`), which depend on the cache of `of-jenkins-runner-1` that
  the other jobs refresh; adding the switch to them would remove that fragility. A standalone build on a workstation keeps the old
  jar in its Gradle cache until it runs with `--refresh-dependencies`. Left for Gradle 10: the `propName value` syntax (48 places), the
  multi-string dependency notation, `Configuration.setVisible`, `afterSuite(Closure)`. The wrappers of the 41 repositories
  moved to 9.8.2 on 2026-10-21 once both plugins were published (build plugin 0.4, SableCC plugin 1.4.0). Checked before the
  change, with the 9.8.2 distribution on each repository alone against the artifacts published by Jenkins: `compile` green for
  39 repositories, `build` green for the two plugin repositories (they have no `compile` task), the tests of `connie` green.
  Not moved: `website` (its `buildWebsite` clones, commits and pushes; not tried on Gradle 9). The Gradle jobs of the 3.0 line
  all run on JAVA 17, which Gradle 9 needs; only the two Maven packaging jobs are on JAVA 11 and do not use the wrapper.
- Gradle 10 preparation (2026-10-25): `help --warning-mode all` in `openflexo-dev` reported 170 deprecations announced as
  errors in Gradle 10: 118 map dependency notations (`group: 'g', name: 'n', version: 'v'`: 80 are the `buildplugin` and
  `buildconfig` classpath lines of the 40 repositories, 38 are module dependencies), 50 `maven { url x }` (the `buildscript` and
  `subprojects` repositories), `afterSuite(Closure)` and `project.project(...)` (both in the build plugin, `testLogging` and the
  `testutils` dependency). The messages located nothing but the build files; the plugin ones were found by the stack trace
  (`apply plugin: 'org.openflexo.buildconfig'` was reported for `url "..."` in `OpenFlexoBuild`). Compile and test tasks add no
  other family; `Configuration.setVisible` (Gradle 11, `gradle-sablecc-plugin`) was dropped too. Fixed: 66 `build.gradle`
  files rewritten by a script (dry-run diff reviewed first; commented lines left alone), `plugin.groovy` (a `TestListener`
  instead of `afterSuite`, `dependencies.project(...)`, `url =`), `SableCCPlugin`. Checked with `--warning-mode fail`:
  `help`, `compile` and the tests of `connie-core` (99/99) pass in the composite, both plugin repositories build. The
  `build.gradle` changes work with the published plugin 0.4; its three own warnings stay until it is published again.
- Tier A, left over: `h2` (legacy sample `pamela-spring-security-uc` only), `xerces` (2.12.2 is the last release),
  `jline` 2.11 (the successor `org.jline` has another API: tier C).
- Tier B: `javax` to `jakarta` (JAXB, servlet, annotation, jaxws, persistence with Hibernate 6).
- Tier C, one technology adapter at a time: POI, docx4j, jena, PDFBox, kafka, milo, OSLC/Lyo, spoon, UML2/EMF,
  xtext/lsp4j, velocity, RSyntaxTextArea/SwingX, Spring Boot application, HttpClient 5 (BUILD-F-2).
- Gradle 9: `project.convention` (used to expose the helpers) and the Artifactory plugin must be replaced or
  re-checked; run the deprecation report first.
- Java code flagged by the scan: `SecurityManager` (3 files), `finalize()` (12 files), `com.apple.eawt` (4 files),
  `--add-modules java.xml.bind` in 3 `build.gradle`.
- Tracking, tool done 2026-10-22: `tools/dependency-report.py` (Python 3 standard library, no build dependency) lists every
  third-party library declared in the workspace (the `OpenFlexoThirdParty` constants and the notations left in the
  `build.gradle` files), its latest stable version on Maven Central and its known vulnerabilities in OSV. It is informative
  (exit code 0; `--fail-on-vulnerability` for a gate). First run: 84 versions, 43 behind the latest stable one, 8 with a known
  vulnerability. A periodic Jenkins job running it is still to do (JENKINS-F-5).
- Jenkins: a JDK 21 tool and 3.0 jobs on it, a JDK 25 canary (needs the user's approval).

**Acceptance.** `./gradlew test` gives the same `Results:` on Java 17 and 21 for every module; no third-party
version is written in a `build.gradle`; a report lists the outdated and the vulnerable dependencies.

### BUILD-F-2 — Leave Apache HttpClient 4.x  ·  `DEFERRED`

**GitHub:** [openflexo-team/openflexo-buildplugin#2](https://github.com/openflexo-team/openflexo-buildplugin/issues/2)

**Problem.** HttpClient 4.5.14 is the end of the 4.x line (no release since December 2022). Its successor
`org.apache.hc.client5` has another package and another API.

**Findings (2026-10-25).**
- `rest-ta` does not use HttpClient in its code (one javadoc `{@link}` in `ContentSupport`). HttpClient 4 reaches it
  through `io.rest-assured:rest-assured` (`AbstractEndPoint`, `GetEndPoint`): 5.3.0 pulls `httpclient`/`httpmime`
  4.5.13, and the latest, 6.3.0, still pulls 4.5.14.
- `oslc-ta` really calls HttpClient 4 (`FlexoOAuthHandlerImpl`) and `net.oauth.client.httpclient4.HttpClient4`
  (`FlexoOAuthHandler`). The Lyo `oslc-java-client` 4.1.0 (latest stable) still depends on `oauth-httpclient4`
  20090913.

**Decision.** Moving to HttpClient 5 makes no sense: no library we depend on offers a version built on it, so it would
add a second HttpClient without removing the first. No `httpClient5()` helper is added. HttpClient 4.5.14 stays, as a
documented exception, until one of the options below is possible.

**Options.** `rest-ta`: replace `rest-assured` by the JDK `java.net.http.HttpClient` (two classes to rewrite), or wait
for a `rest-assured` on HttpClient 5. `oslc-ta`: rewrite the OAuth part without `oauth-httpclient4` and drop the Lyo
client, or wait for a Lyo without it (see `OSLC-D-1`).

**Acceptance.** `rest-ta-test` and `oslc-ta` tests green, no `org.apache.httpcomponents:httpclient` left.

### BUILD-F-3 — Replace jsr305 (`javax.annotation.Nonnull` / `Nullable`)  ·  `TODO`

**GitHub:** [openflexo-team/openflexo-buildplugin#3](https://github.com/openflexo-team/openflexo-buildplugin/issues/3)

**Problem.** jsr305 3.0.2 has not been released since 2017. Guava 33.7 does not bring it anymore, so it is declared
as `compileOnly jsr305()` in `pamela-core`, `flexographicutils`, `gina-swing` and `flexo-foundation` (8 source
files). It also lives in the `javax.annotation` package.

**Options.** JSpecify 1.0.1 (`org.jspecify.annotations.NonNull` / `Nullable`), which is the current standard; or
remove these annotations, which carry little information here.

**Acceptance.** No `javax.annotation.Nonnull` / `Nullable` import and no `jsr305()` helper left.

### BUILD-F-4 — Jackson 3  ·  `DEFERRED`

**GitHub:** [openflexo-team/openflexo-buildplugin#4](https://github.com/openflexo-team/openflexo-buildplugin/issues/4)

**Problem.** Jackson 2.22 is the last line of 2.x. Jackson 3 (3.2.x) moved to the `tools.jackson` packages, with
API breaks.

**Decision.** Stay on 2.x while it is maintained and nothing requires 3. Users: `rest-ta`, `json-ta`,
`pamela-editor`, `http-server`. Re-evaluate when a library of the workspace needs Jackson 3 or 2.x reaches its end
of support.

### BUILD-F-8 — RSyntaxTextArea 4  ·  `DEFERRED`

**GitHub:** [openflexo-team/openflexo-buildplugin#5](https://github.com/openflexo-team/openflexo-buildplugin/issues/5)

**Decision (2026-10-22).** `gina/flexographicutils` stays on the 3.x line: rsyntaxtextarea 3.6.3, autocomplete 3.3.3, rstaui 3.3.2, languagesupport 3.4.1
(from 3.0.4, 3.3.1, 3.3.1 and 3.3.0). Version 4.0 of the first three exists (4.0.1 for rsyntaxtextarea), but RSTALanguageSupport, which brings the code
completion of the editors, has no 4.x (3.4.1 is its latest on Maven Central): the four would not be used together, with a binary compatibility that
nobody checked. `tools/dependency-report.py` reports these libraries as `major` behind: that gap is known and intended.

**To reevaluate** when RSTALanguageSupport 4.x is released. Reported by the 4.0 release notes (not checked here): the default end of line and the matching
brackets configured by the `TokenMaker`, which may matter for the FML and B token makers.

**Manual check before committing the move to 3.6.3** (no automatic test covers it): open the FML editor and the B editor of formod, type, and see the
colouring and the code completion. The two generated token makers (`FMLTokenMaker`, `BTokenMaker`) needed a `yystate()` method (abstract in 3.6.3, absent from 3.3.2; the release in between was not identified).
For `FMLTokenMaker` it now comes from the skeleton, and the Java is generated by `./gradlew :fml-technologyadapter-ui:generateTokenMakers` (JFlex 1.4.1 and the skeleton; the
output of the committed `.flex` is identical to the committed class), see `TOKENMAKERS.md`. `BTokenMaker` has no `.flex` in the repository: its `yystate()` is still by hand.

### BUILD-F-5 — Hibernate 7  ·  `TODO`

**GitHub:** [openflexo-team/openflexo-buildplugin#6](https://github.com/openflexo-team/openflexo-buildplugin/issues/6)

**Problem.** `jdbc-ta` is on Hibernate 6.6 (the last 6.x). Hibernate 7 (7.4, Jakarta Persistence 3.2, Java 17) is the
current line. The adapter uses Hibernate internals (`MetadataBuilderImpl`, `InFlightMetadataCollectorImpl`,
`BasicValue`, `HbnMetadataUtils`): expect another round of changes.

**Acceptance.** `jdbc-ta-test` and `jdbc-ta-ui` green (65 tests, the FML script `TestJDBCQuery` included).

### BUILD-F-6 — Version policy of the build plugins  ·  `DONE`

**GitHub:** [openflexo-team/openflexo-buildplugin#7](https://github.com/openflexo-team/openflexo-buildplugin/issues/7)

**Problem (2026-10-21).** Versions of the plugins changed content without changing number: the build plugin `0.3` is
published by the Jenkins job of each push of the 3.0 branch (and probably of 2.99), into `openflexo-release`, which accepts
overwriting; its `0.4` of September 2025 was never used. The SableCC plugin sat on a branch named `1.3.0` with a Jenkins job
on JAVA 8, and the Artifactory plugin was resolved as `latest.release` in two places and `5.2.0` in a third.

**Decisions.**
- Build plugin: `0.4` (the 40 repositories pin it). A number is published again only while a single line consumes it and its jobs
  refresh their dependencies (done once for the `uiTest` fix, 2026-10-22). Two live lines on one number is what broke 2.99 (JENKINS-D-8):
  never again.
- SableCC plugin: `1.4.0`, built with `--release 17`, branch `3.0`, Jenkins job `gradle-sablecc-plugin-3.0` on JAVA 17. The
  repositories ask for `[1.4.0,)`: 1.3.0 does not work with Gradle 9. The job `gradle-sablecc-plugin-1.3.0` is left as it is.
- Artifactory plugin (`build-info-extractor-gradle`): `5.2.0` everywhere.

**Release order.** SableCC plugin 1.4.0, build plugin 0.4, then the repositories; the wrappers move to Gradle 9 last.

**Resolution (2026-11-24).** Closed by decision of the user. Checked: `buildplugin:0.4` pinned, SableCC plugin `[1.4.0,)` on branch `3.0`, 43 of the 44 repositories with a wrapper on Gradle 9.8.2 (`website` is still on 8.14.3, not a Java build). Accepted, not re-checked: Artifactory plugin `5.2.0` everywhere and the Jenkins job `gradle-sablecc-plugin-3.0`.

### BUILD-F-7 — Libraries with a known vulnerability  ·  `DONE`

**GitHub:** [openflexo-team/openflexo-buildplugin#8](https://github.com/openflexo-team/openflexo-buildplugin/issues/8)

**Problem.** The first run of `tools/dependency-report.py` (2026-10-22) found 8 versions with known vulnerabilities in the
build of the workspace (the unbuilt sample `pamela-spring-security-uc` is left out).

| Library | In use | Where | Way out |
|---|---|---|---|
| `pdfbox` | 2.0.2 | `pdf-ta` | latest 2.0.x: same major version, no API change expected |
| `vertx-core`, `vertx-web` (and `vertx-auth-htpasswd`, `-web-client`, `-unit`, `-junit5` for consistency) | 4.3.6 and 4.3.7 | `http-server` | latest 4.x first; 5.x later (138 tests in `http-server` as a net) |
| `guava` | 27.0-jre | `gradle-sablecc-plugin` | only `CaseFormat` is used: replace it and drop the dependency (a new plugin number) |
| `jena-core` | 3.1.0 | `owl-ta` | tier C (Jena 5/6) |
| `kafka-clients` | 0.10.2.0 | `kafka-ta` | tier C (Kafka 3/4) |
| `velocity`, `velocity-tools` | 1.7, 2.0 | `ta-doc-generator` | no fixed version of 1.x: Velocity 2.x or another template engine |

**Done 2026-10-22 (lot A3).** `pdfbox` 2.0.37 and the Vert.x modules 4.5.35, written in the `build.gradle` of the module: each is used by one module only, so
no helper was added (a helper changes the published build plugin, which would need a new number). `pdf-ta` 19 of 19 (the test closed the
`COSDocument` that belongs to the `PDDocument` and read the page afterwards; pdfbox 2.0.x refuses a read after the close, the test was
fixed), `http-server` 138 of 138.

**Done 2026-10-22 (lots A3 and C1).** Kafka: `kafka-clients` 0.10.2.0 to 4.4.0 (clients 4.x need a broker 2.1 or newer, KIP-896);
`poll(long)` is gone, `KafkaListener` uses `poll(Duration)`; the producer and consumer properties moved to `KafkaClientProperties` and a
new test (`TestKafkaClientProperties`, no broker) creates both clients with them: `retries=0` with `acks=all` is still accepted. The
protocol with a real broker was not tried. Velocity: `velocity` 1.7 and `velocity-tools` 2.0 (unused) replaced by
`velocity-engine-core` 2.4.1 in `ta-doc-generator`, with `space.gobbling=bc` to keep the former layout; a new test parses and renders the 22
templates, with an empty generator (syntax and directives only: the generated text was not compared, the generator needs a running
application).

**Jena (lot C2).** `jena-core` 3.1.0 to 5.6.0 (Jena 6 needs Java 21, the floor is 17) in `owl-ta`. API changes: `ModelMaker`, `GraphMaker`
and `SimpleGraphMaker` moved to `org.apache.jena.ontology.models` (`OWLOntologyLibrary`), `RDFWriter` is `RDFWriterI` (`OWLOntologyResourceImpl`),
and the readers of N3 and Turtle are no longer in `jena-core`: `jena-arq` 5.6.0 is a dependency now (`OWLOntology` reads N3).
`owl-ta-test` 40 of 40, `owl-ta-ui` 39 of 39, `owl-modeler` 3 of 3, the 48 UI tests keep their one known failure
(`TestFIBOWLClassSelector.selectRootClass`, JENKINS-D-6). A `NullPointerException` in the log, in the loading of the imports
(`OntDocumentManager.loadImport`; `OWLOntologyLibrary.openModel` answers `null` for a model it does not know), is the same with Jena 3.1.0.
The whole ontology API of Jena (`OntModel`...) is deprecated for removal: the next step is the new `org.apache.jena.ontapi` of Jena 5.4 and later.

**Guava of the SableCC plugin (lot C3).** `guava` 27.0-jre was used for one conversion (`CaseFormat`) in an error message: replaced by
`SableCCTask.toLowerUnderscore`, with a test (the first of that repository), and the dependency is gone (the plugin has no third-party
dependency left but SableCC itself). The plugin keeps the number 1.4.0, published again like the build plugin 0.4 (only the 3.0 line uses it,
36 of 41 Gradle jobs refresh their dependencies). The parsers of the workspace regenerate twice in a row with it.

**Left (2026-10-22 report).** No known vulnerability in the build of the workspace once the report is rerun (the previous one had 8).

**Acceptance.** `tools/dependency-report.py` reports no known vulnerability for the build of the workspace.

**Resolution (2026-11-24).** The dependency report (`tools/dependency-report.py`), rerun over the whole workspace, lists 83 libraries and no version with a known vulnerability (OSV); the report of 2026-10-22 had 8. The next step on Jena (the new `org.apache.jena.ontapi`) is an evolution, not a vulnerability.

### BUILD-F-11 — Align the versions of the libraries that several technology adapters bring  ·  `TODO`

**GitHub:** [openflexo-team/openflexo-buildplugin#11](https://github.com/openflexo-team/openflexo-buildplugin/issues/11)

**Problem (2026-12-17).** The bundles of the technology adapters for the FML language server (`BUILD-F-10`) are put together on one
classpath, where only one version of a library can win. Measured on the 24 adapters of the workspace, several bring different versions of
the same library, outside the central versions of `OpenFlexoThirdParty`:
- Jackson: 2.22 (`json-ta`, `rest-ta`) against 2.12.4 (`java-ta`);
- Jena: 5.6.0 (`owl-ta`) against 2.7.1 and `jena-iri` 0.9.2 (`oslc-ta`);
- JAXB and its API: 4.0.9 (`docx-ta`), 4.0.2 (`jdbc-ta`), 2.3.6 (`opc-ua-ta`), with `jakarta.xml.bind-api`, `istack-commons-runtime`,
  `jakarta.activation-api` and `angus-activation` following;
- pdfbox `fontbox`: 2.0.37 (`pdf-ta`) against 3.0.8 (`docx-ta`);
- `org.jetbrains:annotations`: 24.0.1 (`markdown-ta`) against 26.1.0 (`opc-ua-ta`);
- `jcl-over-slf4j`: 2.0.17, 2.0.18, 2.0.20, 1.6.1 (removed by the alignment of `org.slf4j` decided in `BUILD-F-10`).

The application has the same question when it ships several adapters.

**Goal.** A central version (or a reason not to) for each of these libraries, so that any set of adapters can share a classpath.

**Acceptance criteria.** Recomputing the bundles of the 24 adapters shows no library in two versions, or each remaining case is explained.

## Packaging

### BUILD-F-9 — A `jpackage` task for the applications  ·  `DONE` (2026-10-24), follow-ups open

**GitHub:** [openflexo-team/openflexo-buildplugin#9](https://github.com/openflexo-team/openflexo-buildplugin/issues/9)

**Problem.** The 2.99 installers came out of a Maven + Ant chain (launch4j, appbundler, `genisoimage`) that bundled no Java runtime and
only ran on Java 8. With Java 17, `jpackage` can build native installers that embed their own runtime.

**Done.** Any project that applies `application` gets a `jpackage` task and a `jpackage { }` block (`OpenFlexoJPackage`):
`appName`, `vendor`, `description`, `iconMac` / `iconWindows` / `iconLinux` (or `icon`), `type`, `jvmOptions`, `addModules`,
`console`, `extraArgs`. The jar and the `runtimeClasspath` are staged in `build/jpackage/input`; the result is in
`build/jpackage/dist/<type>/`. `-Pjpackage.type=<type>` overrides the type. `distTar` produces a `.tar.gz` whose start script
carries the same JVM options. `jpackage` cannot cross-build: the installers of the three platforms come from a GitHub Actions
workflow of `openflexo-packaging`, published by the Jenkins job `openflexo-packaging-3.0--PUBLISH`.

**Verified.** `.dmg` (macOS) opens and runs; `.deb`, `.rpm`, `.exe` and the Server image are built, and the image is started in the workflow;
the `.deb` installs under `/opt/<package>/` with a launcher in `bin/`.

**Open.**
- A menu entry on Linux (`--linux-shortcut`, `--linux-menu-group`): the `.deb` has none today.
- An `.msi` instead of the Windows `.exe` (`type = 'msi'`) for silent installation.
- Signing and notarization (macOS), code signing (Windows): needs an Apple Developer account and a certificate.
- `arm64` builds (macOS Apple silicon, Linux) next to `x86_64`.
- The `.exe` and the Linux packages have not been run by the user yet.

### BUILD-F-10 — A bundle per technology adapter, for the FML language server  ·  `DONE`

**GitHub:** [openflexo-team/openflexo-buildplugin#10](https://github.com/openflexo-team/openflexo-buildplugin/issues/10)

**Problem (2026-12-17).** The FML language server supports a technology adapter when the jars of that adapter are on its classpath
(`CORE-F-37` in openflexo-core). Nothing produces those jars as a unit today: an experiment had to compute them by hand for `json-ta`.

**Verified by the experiment.** For JSON, the bundle is the runtime classpath of `json-ta` minus the jars of the `fml-lsp` distribution:
5 jars (`json-ta`, `flexo-ontology`, `jackson-databind`, `jackson-core`, `jackson-annotations`).

**Decided with the user (2026-12-17, see `CORE-F-37` in openflexo-core; the reference was changed by G7 below).**
- **Applied to every adapter.** The build plugin adds the task to every module named `*-ta`, as it adds `jpackage` to the applications.
- **Server classpath by resolution, not by a list.** The task resolves, in one configuration, the runtime classpath of the adapter
  module and that of `org.openflexo:fml-lsp` of the same OpenFlexo version, then keeps what the server does not have, compared by Maven
  coordinates (group and name), not by file name. The build fails if the adapter raises the version of a jar of the server: on one
  classpath only one version can win.
- **Form.** A zip holding `lib/*.jar` and a manifest `bundle.json`: identifier and version of the adapter, OpenFlexo version and version of
  the server it was computed against, the jars with their coordinates and SHA-256, a heap advised for the server (optional).
- **Publication.** An artifact of classifier `lsp-bundle` added to the existing Maven publication, so the Jenkins job of each adapter
  publishes it on Artifactory with its jars; it is also copied to downloads.openflexo.org (`VSCODE-F-4` in openflexo-vscode).
- **First adapters**: those of `mom-challenge`, JSON (validated by the experiment), CSV, DocX, OWL.

**Measured (2026-12-17, composite openflexo-dev, a throw-away init script).** The 24 modules named `*-ta` of the workspace all resolve.
JSON 5 jars (2.6 MB, those of the experiment), CSV 3 (0.3 MB), OWL 22 (12.1 MB, `owl-ta-rc` included), DocX 28 (18.9 MB, no UI library);
the largest are kafka (20.5 MB), opc-ua (19.7 MB) and docx. One adapter raises a version of the server: `opc-ua-ta`, `slf4j-api`
2.0.18 to 2.0.20 (the server gets 2.0.18 through jgit, opc-ua the central version `SLF4J`). Several bundles contradict one another
(`BUILD-F-11`). `diagram-ta` brings `gina-core` and `diana` in its non-UI module. `fml-lsp` adds to the core runtime (`flexo-foundation`,
`fml-parser`, `flexo-foundation-rm`: 70 jars) only 7 jars (`fml-lsp`, lsp4j, xtend, xbase), and the 24 bundles computed against the
core runtime are identical to those computed against `fml-lsp`.

**Decided with the user (2026-12-17, phase 2).**
- **G7 – The reference is the core runtime, not `fml-lsp`.** A bundle is the runtime of the adapter minus that of `flexo-foundation`,
  `fml-parser` and `flexo-foundation-rm` of the same OpenFlexo version (helpers of the plugin, no new module): it is complete in any
  headless host built on the core that loads FML units (the language server, `openflexo-server`), not only in `fml-lsp`. `bundle.json`
  names these three coordinates. The check that a version is raised is made against both the core runtime and the runtime of `fml-lsp`.
- **G2 – The build fails on a raised version**, and `slf4j` is aligned: the plugin forces every `org.slf4j` module to the central
  `SLF4J` in all the builds (this also removes the `jcl-over-slf4j` conflicts between bundles).
- **G3 – Conflicts between bundles**: the manifests carry the coordinates of every jar; the VS Code extension keeps the highest version of
  a module present in several bundles and warns (`VSCODE-F-1`); the conflicts measured are recorded in `BUILD-F-11`, to align the central
  versions.
- **G1 – One code for both manifests.** The plugin writes the jar list of `bundle.json` and of the manifest of the server distribution
  (`CORE-F-38`, a `lspServer { }` block declared by `fml-lsp` only), in the same format.
- **G6** – `diagram-ta` is only noted here (not one of the first adapters).
- **After the review (2026-12-17).** A failing bundle blocks the publication of its adapter, jar included (strict: a conflict is fixed
  at the source; a missing or stale `fml-lsp` on Artifactory blocks the jobs of the adapters until the core is published). `slf4j` is
  forced with `useVersion`, which may also lower a newer version asked by a library: one version everywhere, raised centrally when
  needed. The jar of every adapter carries `Implementation-Version`, so that the server lists the adapters with their version.
- The bundle is built by a task `lspBundle`, run by the publication or on request; `compile` and `test` do not change. The plugin stays
  `0.4`, published again (`BUILD-F-6`: one line consumes it): the Jenkins jobs of the 3.0 line must refresh their dependencies once.

**Points of attention.** `owl-ta` depends at run time on `owl-ta-rc`, a resource center, which goes into its bundle and is loaded by the
server; the memory of the server with several adapters; the snapshots of Artifactory are those of 2026-11-28 (no build is triggered by a
push, `JENKINS-D-2`): a bundle computed by Jenkins is only as recent as the core published before it.

**Progress (2026-12-17) — implemented in the plugin, not published yet.**
- `lspBundle` (a `Zip`, `build/distributions/<module>-<version>-lsp-bundle.zip`) in every `*-ta` module, added to the `mavenJava`
  publication with the classifier `lsp-bundle`; `lspBundleManifest` writes `bundle.json` and fails when the adapter changes the version of
  a module of the core runtime or of the runtime of `fml-lsp` (up or down). Jars only (a packaging pom, `org.apache.wink:wink` of
  `oslc-ta`, is left out). `bundle.json`: `name` (the module, `json-ta`: the identifier of the adapter is only known at run time),
  `version`, `openflexoVersion`, `reference` (the three modules of the core runtime), `checkedAgainst` (`fml-lsp`), `jars` (`file` as
  `lib/<jar>`, `coordinates`, `sha256`, the format of the manifest of the server), `heap` when a `lspBundle { heap = '...' }` block gives
  it. The jar of each adapter carries `Implementation-Title` / `Implementation-Version`, so that the server lists the adapters with their
  version (`CORE-F-37`).
- The plugin forces every `org.slf4j` module but `slf4j-log4j12` to `SLF4J` (2.0.20).
- Checked in the composite: the 24 bundles build; JSON 5 jars, CSV 3, DocX 28, OWL 22; `opc-ua-ta` passes once `slf4j` is aligned;
  `oslc-ta` (14 tests) and `opc-ua-ta-test` (8) stay green; published to a temporary Maven repository, `json-ta` gives its jar and its
  `-lsp-bundle.zip`. With the four bundles on the classpath of `bin/fml-lsp` (`FML_LSP_CLASSPATH`), the six units of `mom-challenge` go
  from 166 errors to none, the four adapters are listed with their version, the heap after GC stays under 61 MB.
- Reviewed (`openflexo-reviewer`); fixed after it: the pom in the bundle of `oslc-ta`, the jar paths of `bundle.json`, the lookup of
  `openflexo` in a parent project and `Configuration.setVisible` (both removed by Gradle 10/11), the versions of the adapters.
- **Published (2026-12-17).** Plugin `0.4` republished (`openflexo-buildplugin-3.0` #28), then two cascades (`openflexo-core-3.0` #162 and
  #163, each followed by the adapters): the `-lsp-bundle.zip` of 21 adapters is on Artifactory (`openflexo-snapshot`), each from the last
  build of its adapter, sizes as measured locally (JSON 2.4 MB, DocX 17.3 MB, OWL 11.0 MB). Missing at first: `mcp-ta` (its job failed before
  Gradle: `gradlew` was not executable in git), `capella-ta` (no Jenkins job), `b-ta` (`formod-3.0` is not in the cascade). On 2026-12-18,
  `gradlew` made executable (`openflexo-mcp-3.0` #9) and the job `openflexo-capella-3.0` created (#1, UNSTABLE on its own tests,
  `CAPELLA-D-1` and the inspectors test of the template): both bundles are on Artifactory. Only `b-ta` is left (`formod-3.0` is not in
  the cascade).
- **Naming on Artifactory.** The bundle is deployed before the jar, so Artifactory gives it the snapshot number of the previous build and
  replaces the file of that build: the latest `-lsp-bundle.zip` carries the number of the previous jar (`json-ta-3.0-…-154-lsp-bundle.zip`
  next to `…-155.jar`) but was created by the same deploy as the latest jar. A client that asks for `3.0-SNAPSHOT` with the classifier
  gets the latest bundle; one that pairs a bundle with a jar by their timestamped number does not.

**Acceptance criteria.** For JSON the bundle holds the 5 jars of the experiment; with the bundles of JSON, CSV, DocX and OWL on the classpath
of the server, the units of `mom-challenge` show no diagnostic caused by a missing adapter (`CORE-F-37`); an adapter that raises the
version of a jar of the server makes the build fail with a message naming it.

**Resolution (2026-12-18).** The acceptance criteria are met (above). `formod-3.0` #2 (started by hand on 2026-12-18) built and published the
bundle of `b-ta`: the 24 adapters of the workspace have their `-lsp-bundle.zip` on Artifactory. Left apart: `formod-3.0` is not in the
Jenkins cascade, so the bundle of `b-ta` is only as recent as the last build started by hand; the versions to align between adapters are
`BUILD-F-11`.

**Decided with the user (2026-12-18).** `formod-3.0` stays out of the cascade, started by hand: rebuild it after a change of the core or of
the build plugin that its bundle must follow.
