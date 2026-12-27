# gslint Changelog

## 0.102.0 - 2026-12-27

- Most rules now check the arguments of `super(...)` and `this(...)` when one statement follows the call
- `complexity`, `quality`, `outline`, `counts`: a constructor's `super(...)` or `this(...)` call is now measured when one statement follows it
- A `@Generated` method or nested class no longer makes `lint`, `outline` and `doctags` skip the whole file
- `system-property-env-scope`: `System.Properties` is checked like `getProperties()`
- `print-stack-trace`: a subclass's own overload, such as `printStackTrace(tag)`, is no longer flagged
- `allowedPackages=*` now also covers files with no package
- A member's `@SuppressWarnings` now works when missing types make two overloads look alike
- Embedding: service `execute` returns a result object with `exitStatus()` instead of an `int`, and throws `IllegalStateException`, not `IOException`, for an unwritable report
- Embedding: `run` is now `analyze` on `CountsService`, `DocTagsService` and `DuplicateService`, `OutlineService.runOutline` is now `execute`
- Embedding: new `RulesService`, `InitConfigService`, `DiagnoseService` and print-free `LintService.analyze`; `OutlineService.analyze` ignores `--output` and `--output-dir`
- Embedding: rule-config key methods, including `LintService.getAllRuleConfigKeys()` and `RuleConfiguration.printHelp`, use `RuleConfigKey` objects instead of string arrays
- Embedding: `Main.run(argv, CommandExtension...)` adds wrapper flags to built-in commands; `CommandErrors.describe(e)` gives the error line a command prints
- `--turbo-parse`: a rule result's `label()` is now the rule's display name, as without turbo
- `--turbo-parse`: a rule that overflows the stack is recorded as a rule error instead of ending the whole run
- `debug-only-catch`: a `continue` or `break` that leaves the catch block now counts as handling
- A member-level `@SuppressWarnings` now works for more rules, such as `field-order` and `unused-private-member`
- `coverage --jacoco-report`: property getters and setters that ran are now counted as tested
- `quality --jacoco-report`: the missed branches of property getters and setters now count toward `coverageDebt`
- `constants --inconsistent-usage`: constants with a value longer than 40 characters are now matched
- `long-line`, `embedded-tab`, `excessive-newlines`, `hidden-unicode`: a member-level `@SuppressWarnings` now works
- `field-order`: an annotated abstract property is no longer reported as a misplaced field
- `counts`, `doctags`: errors on stderr now have the time and level prefix the other commands use
- Errors and warnings that quote a config file or a flag value now show control characters as visible escapes

## 0.101.0 - 2026-12-26

- `map-returns-collection`: no longer flags a `map` because a nested lambda or anonymous class returns a collection
- `threadlocal-static`, `prefer-stringbuilder`: no longer flag a missing type because its name or initializer contains "ThreadLocal" or "StringBuffer"
- Rule API: logger, source-text and call-argument helpers moved from `RuleUtils` to `LoggerTypes`, `SourceText` and `CallArguments`; custom rules must update their imports
- `quality --lint` and `--rule-risk`: generated files are skipped by the lint pass as in `lint`, with `--include-generated`, `--skip-path-patterns`, `--generated-markers` and `--generated-marker-scan-lines`; their metrics stay
- `quality`: new `--rule-severity` and `--rule-weight`, as in `lint`; JSON violations carry a configured `weight`
- `quality --lint`: findings a rule reports for the whole run appear in SARIF and in a new `runFindings` list in JSON, never scored
- `quality --outline FILE`: also writes what `outline --cross-file --output FILE` writes, from the same parse; fails when two files define one type
- `quality --outline-hook` and `QualityService.execute(args, lintHook, outlineHook)`: `OutlineHook`s take part in that document
- `quality --outline` is experimental: `outline`'s other options, such as `--minify`, `--output-dir`, `--skip-trivial-members` and `--max-callee-refs`, are not supported yet and keep their defaults
- `quality`: `QualityService.execute` treats a null `format` as `text` instead of failing after the analysis
- `print-statement`, `print-stack-trace`, `system-exit`, `thread-sleep`, `process-spawn`: new `allowedPackages` and `allowedClasses` keys, for places such as a command line entry point
- `system-property-env-scope`: `allowedClasses` now also allows the classes nested in an allowed class, including anonymous ones
- `duplicate-branch-code`: quoted values for `minTokens`, `similarityThreshold` and `exactOnly` are no longer ignored
- `too-many-args`, `missing-braces`, `hardcoded-hex-token`, `ambiguous-call-args`, `max-file-size`, `max-lines`: a whole-number key set by an embedder as a `Long` or a `Double` such as `50.0` is no longer ignored
- `formatConfigKeys(format)` on `LintService`, `QualityService`, `ComplexityService`, `CoverageService`, `AstdumpService`, `CountsService` and `DocTagsService`: embedders can list the `--format-config` keys
- `RULES.md`: rules with config keys but no code example, such as `long-line` and `max-lines`, now show their description and keys

## 0.100.0 - 2026-12-23

- `lint`: two files that declare the same type are each analyzed against their own code, with a warning
- `--format-config` and `--rule-config` no longer crash on a value that is a single quote
- `--rule-config`: a boolean key set to `1` is now read as true
- `--turbo-parse`: rule config values keep `;` and quoted spaces from a config file
- SARIF: a configured severity of `error`, `note` or `none` is now the result's level, instead of `warning`
- SARIF, Markdown and IntelliJ output now say when a hook aborted the run and the results are incomplete
- `empty-catch`, `empty-finally`: calling a block such as `onError(e)` now counts, so the handler is no longer flagged as empty
- `debug-only-catch`: calling a block also counts, so a catch that logs at debug level and calls `onError(e)` is no longer flagged
- `sql-injection`, `command-injection` and other taint rules: a sink inside the arguments of a block call is now reported
- `wrong-null-guard-operator`: also reports calling a block that is null, as in `if (cb == null) { cb() }`
- `unused-local`: the advice to keep the initializer now covers block calls, and no longer appears for a lambda
- `redundant-block-code`: no longer flags a call that takes a block call's result
- `outline --skip-trivial-members`: a function that calls a block is no longer treated as trivial
- `floating-future`, `void-in-string-template`, `call-in-expansion`: calls of a block value are checked too
- `constants`: a constant passed to a block is a method argument, not `OTHER` or a boolean `if` condition
- `quality`: new `--lint-hook` and `QualityService.execute(args, hook)` run a `LintHook` in the embedded lint pass, so its rules, skips and rewritten findings count in scores, SARIF and baselines
- `zip-slip`: a later assignment no longer lets an earlier check cover a second entry, and only `File` and `Path` methods count as canonicalization
- `xxe-unsafe-factory`: also checks `super(..)` and `this(..)` arguments and `newDefaultInstance`, and hardening a same-named field or a local of another anonymous class method no longer counts
- `malformed-suppression`: a missing type in a class no longer gets `@SuppressWarnings(TOKEN)` flagged when the constant `TOKEN` is `"unchecked"` or another non-gslint value
- `eval-usage`: also flags `eval(...)` in annotation arguments
- `unused-private-member`: no longer flags a member used only in an annotation or a default parameter value
- `forbidden-types`: also checks code in the arguments of Gosu annotations
- `gosu-restrictions`: also checks code inside a class's annotation arguments and classes nested in anonymous classes, and a suppression no longer hides a finding of another declaration on the same line
- `gosu-restrictions`: checks more code in strings, `.gst` files, and more ways of using a member
- `CrossFileRule`: a plain top-level `var` in a `.gsp` or `.gst` file is passed to `collect` once, not twice
- `quality --rule-risk help`: lists experimental rules when `--enable-experimental-rules` is set
- `@SuppressWarnings` on a property getter or setter of an anonymous class now suppresses its findings
- Embedders: a config value starting with `@`, or `--`, no longer fails the run when your code already set that flag
- Custom rules: a `double` config key with no default no longer crashes `lint` and `quality`, and a `boolean` one is no longer reported as `false`
- As always: the taint engine is a best-effort, intra-procedural heuristic, not a sound or complete analysis - a clean scan is not a security guarantee, and the fixes above narrow known gaps rather than close them entirely

## 0.99.0 - 2026-12-22

- New rule `malformed-suppression`: `@SuppressWarnings("gslint:...")` with invalid metadata, no rule name or a value Gosu cannot evaluate; other values such as `"unchecked"` are ignored
- New rule `expired-suppression`: `@SuppressWarnings("gslint:...")` whose `until` date has passed; silent unless `expired=report` is set
- New rule `gosu-restrictions` (off by default): reports types, packages, members and language features that Gosu 1.18.18's `Restrictions` would reject, on any supported Gosu version
- `@SuppressWarnings("gslint:<rule>;until=<yyyy-MM-dd>;reason=...")`: a suppression can carry `reason`, `until`, `kind` and `ticket`; after the `until` date the finding is reported again
- `lint` and `quality`: new `--suppression-config` sets how passed dates are treated (`expired=enforce|report|ignore`), the date used as today (`asOf`) and the latest date allowed (`maxDate`)
- `lint --show-suppressed` lists the findings hidden by `@SuppressWarnings` with their metadata, in JSON as `sourceSuppressedViolations` and in SARIF as `suppressions` of kind `inSource`
- `outline`: `annotationDetails` of `@SuppressWarnings` gains `suppressionDetails` (rule, `until`, metadata and mistakes of each gslint value); the SQLite loader fills `member_suppressions` and `class_suppressions`
- `dynamic-receiver`: also flags `dynamic.Dynamic` return types (interface and abstract methods included), explicit `as dynamic.Dynamic` casts and by-name access on a bean (`pet["Name"]`)
- `lint` and `quality`: a misspelled rule config key (`long-line:maxLenght=100`, inline or in a `--config` file) now logs a warning with a suggestion instead of being silently ignored
- `lint` and `quality`: a custom rule can be configured by the class name given in `--rules`, which was silently ignored
- `lint`, `quality`, `coverage` and `outline --cross-file`: a subclass that overrides one half of a property is no longer given the superclass's findings, dependencies or calls for the other half
- `lint --turbo-parse`: runs serially with a warning when a custom or lifecycle rule, `--additional-jars`(`-file`) or `--additional-default-packages` is used, instead of losing findings
- `lint --turbo-parse` fix: experimental rules now run instead of reporting every file clean
- `lint --turbo-parse` fix: findings keep their class and function (SARIF locations and fingerprints), and files keep the serial order
- `quality --rule-risk`: accepts custom rules (token or class name) and experimental rules; a rule listed twice keeps the last value and logs a warning
- `lint --invalidates` and `LintHook.getInvalidationRules()`: a custom rule can be named by its class name
- Embedders: `QualityCalculator`, `QualitySummary`, `DuplicateTextFormatter`, `ConstantsTextFormatter`, `DocTagRecord`, `AstNode` and `ParsedFile` are now created with `X.builder(...)`
- Embedders: `Branding.withSuppressionSlug("petstore")` makes `petstore:<rule>` work in `@SuppressWarnings` next to `gslint:<rule>`
- Custom rules: `BaseRule.addUnlessSuppressed(...)` and `addUnlessSuppressedInAnonymousClass(...)` replace `countSuppressed()`

## 0.98.0 - 2026-12-21

- New rule `eval-usage`: flags `eval(...)` expressions, which compile and run a string as Gosu code at runtime
- New rule `jvm-global-default-mutation`: `Locale.setDefault`, `TimeZone.setDefault` and `Locale.Default = ...` / `TimeZone.Default = ...`, which change a default every thread shares
- `forbidden-types`: also checks parameter and return types, inferred locals, method-call receivers and field initializers
- `forbidden-types`, `static-map-forbidden-type` and `annotated-base`: match whole names or `*` globs instead of substrings; prefix configs need a `*` (`java.io.Object*`)
- `file-write`: also flags `new java.util.Formatter(...)` on a file name or `File`, and Gosu's `Map.writeToPropertiesFile`
- `system-property-env-scope`: also restricts `Boolean.getBoolean`, `Integer.getInteger` and `Long.getLong`; new `denyAll` key flags every call and ignores the allowlist
- `reflection-use`: also flags the `java.lang.invoke` method-handle API (`MethodHandles.lookup()`, `findVirtual`, `handle.invoke`)
- `lint --rule-config help` and `init-config`: list the keys custom rules declare through `describeConfigKeys()`; `init-config` gains `--lint-hook` to register them
- `coverage`: a bad `--test-class-pattern` now exits 1 with an error line instead of a stack trace
- Custom rules: a token another rule holds, a missing `@RuleToken` or a missing no-arg constructor now fails at registration, and package-private rule classes run
- Embedders: `astdump`, `complexity`, `constants`, `coverage`, `emit` and `duplicate` now have exit-free `*Service` classes (`AstdumpService`, `DuplicateCliService`, ...); `diagnose` and `init-config` are also exit-free
- Embedders: command services apply flag keys from `configSources` (warning on unknown keys) and refuse invalid flag combinations (such as `--enable-shape-fallback` without additional jars) on programmatic `*Args`, matching the CLI
- `outline`: the pipeline now lives in `OutlineService` (logged under `org.gslint.cmd.OutlineService`), and `OutlineCommand` is only the CLI adapter
- CLI: `Main.run(String[])` returns the exit status and only `Main.main` calls `System.exit`; the `*Command.run` methods are gone, use `*Command.execute`
- `.gsp` and `.gst`: a plain top-level `var` initializer is reported once instead of twice; `redundant-cast` and the other compiler-warning rules now also check `static`, `private` and annotated ones 
- Added support for Gosu 1.18.18

## 0.97.0 - 2026-12-17

- `lint` Markdown `--format-config`: new `locationStyle=path-line` prints rule-layout findings as `- path:line` with the message on the next line
- `lint` Markdown: an annotation mention such as `@SuppressWarnings("gslint:long-line")` stays in one code span with its arguments instead of splitting after the name
- `lint` Markdown: new `pathEllipsis=false` shortens to `foo/Bar.gs` instead of `.../foo/Bar.gs`
- `empty-catch`: a catch body that only `continue`s or `break`s is no longer flagged, like a `return`
- `quality --duplicate`: the JSON `duplication` block now holds the same sections `duplicate --format json` writes, which gain `groupId` and member `tokenCount`
- `duplicate --format json` and `quality --duplicate`: new `summary.settings` records the algorithm, thresholds and minimums the run used, defaults included
- `lint --turbo-parse` fix: runs from the packaged jar no longer fail at random with "Turbo-parse failed: InvocationTargetException" (workers closed each other's copy of the jar), and a turbo failure now names its root cause
- `lint --turbo-parse`: runs serially below 500 files (hidden `--turbo-min-files`), where the cold start of each worker made it slower than serial
- gslint Viewer: duplicate groups from `quality --duplicate` and `duplicate --format json` reports show in a new Risk / Violations / Duplicates tab row

## 0.96.0 - 2026-12-15

- `lint --report`: new Markdown layouts (`header-rules` default, `summary-rules`, `header-summary-rules`, `header-files`, `summary-files`, and `header-summary-files`)
- `lint` Markdown `--format-config`: new `ruleSort=count|token` (busiest rule first by default in rule layouts and `fileStyle=lines`), `ruleSummaryStyle=cloud|table` (in all `header-*` layouts), and `fileStyle=blocks|lines` (replaces `compact` for by-file layouts)
- `lint` Markdown `--format-config`: new `<summary>` and detail controls `cwe=off|text|link`, `cweTooltip=title|description|none`, `cwePills=true|false`, `summaryCount=violations|distinct|none`, `showSeverity=true|false`, and `showIncludeLabel=true|false`
- `lint` Markdown `--format-config`: `pathSegments` now defaults to `5` (`0` keeps full paths)
- `lint` Markdown `--format-config`: new `ruleDescriptions=off|header|body` (`summary-rules` and `header-summary-rules`) and `ruleCloudLinks=true` (GitHub-only anchor links in `header-rules` and `header-summary-rules`)
- `lint`, `quality`, `duplicate`, `constants`: a blank `--output` format or path now fails up front instead of after the analysis
- `coverage`: a bad `--additional-jars-file` now exits 1 with an error line instead of a stack trace
- `astdump`: the reflection operator `pet["Name"]` is labeled `["Name"]` (`[...]` for a computed key) instead of an empty label
- `lint` SARIF: findings from class-level rules (`constructor-order`, `field-order` and the others) name their class in `logicalLocations` (not under `--turbo-parse`)
- `lint` fix: a `@SuppressWarnings` on a constructor adds the number of findings it hides to the suppressed total, as on a function, instead of always 1
- Experimental support for non-Gosu custom rules: `RuleLifecycle.runFindings` and the `RunRule` and `CrossFileRule` base classes let a rule report findings on any file, such as a `.properties` file next to the sources

## 0.95.0 - 2026-12-13

- `outline`: annotations also report their argument values (`annotationDetails`), an unresolved annotation is marked
- `outline`: a scalar constant computed from other constants gets its `value`, folded only across valid Gosu classes
- `lint` and `quality`: new `external-id` rule-config key puts your own rule ID on each finding and rule entry in JSON and SARIF output
- Rule config: a rule that sets other keys now still takes the `*` severity and weight, one key at a time (before, any key switched `*` off for that rule)
- `override-grouping`: a private helper that an override calls is no longer flagged between overrides; `allowPrivateHelpers=false` restores the old behavior
- `astdump`: each declaration's modifier clause is labeled with its modifiers (`private static`, `override`); plain public declarations stay unlabeled
- `date-time-format`: also checks `FastDateFormat`, `DateFormatUtils`, `Date.toStringWithFormat` and `@JsonFormat(:pattern = ...)`, and follows pattern constants from other Gosu classes
- Experimental support for non-Gosu custom rules: new `RuleLifecycle` SPI runs a rule's setup once per run and lets rules share a run-wide value such as an index (not under `--turbo-parse`)

## 0.94.0 - 2026-12-11

- Source-text scanner fix: comments and `${...}` string templates no longer confuse generated-file detection, comment counts, or rules such as `embedded-tab`, `cls01g-readonly-array`, `property-getter-parens` and `empty-control-body`
- `blank-line-before-else` fix: a blank line inside a one-statement `else`, or inside the then-block before `} else if`, is no longer reported, and one before an `else` that opens with a comment or an Allman `{` now is
- `missing-braces` fix: a braced body that opens with a comment ending in `)` or `else` is no longer flagged
- `deep-inheritance` fix: the interface check counts written interfaces, so five no longer report as six
- `lint --try-harder`: rules that read source text skip re-parsed paren-less getter bodies, one warning per run says so, and line numbers inside messages are file lines
- `lint` fix: setting a severity or weight no longer blanks the message of `misspelled-function-name` or of a custom rule that overrides `getSummary()`
- `lint --try-harder` fix: opaque getter re-parses are cached once per file, body extraction skips comments, strings, inner classes and bodyless getters, and `indent-alignment` skips snippet-relative getter offsets
- `--include` accepts `label=pattern` (`pets=src/petstore/**`): JSON reports record each file's `includeLabel` and `metadata.includes`, `lint` and `quality` text and markdown add a per-label table
- `quality` fix: method counts, ratios and risk scores leave out compiler-generated members (field-property accessors, enum `valueOf`/`values`, delegate forwarders), with or without `--jacoco-report`
- `quality` fix: test coverage ratios count only methods of the class, so a test that only reads a constant, a field or an enum constant no longer counts as testing a method
- `quality` fix: `ifaceCount` counts only the interfaces written in the class's own `implements` clause, not the `IGosuObject` the compiler adds 
- `quality --jacoco-report`: for classes the report lists, the report replaces the estimate, so a method a test names but that never ran is untested and gets no indirect credit; new `--jacoco-mode additive` keeps the old add-only merge
- `quality` JSON: each file's `coverageExplanation` gives the scored ratio and the `testCov` points with and without the JaCoCo report; new `--explain-coverage` adds where each method's coverage came from
- `quality` JSON: the numbers the Markdown report shows are in the JSON too (`analyzedLines`, `analyzedTestClasses`, `analyzedTestMethods`, `cycleCallsOut`/`cycleCallsIn`, `maxComplexityLine`, `jacocoReportSha256`)
- gslint Viewer: the stability columns show `-` instead of `0.50` for a file with no coupling, as text and CSV do
- gslint Viewer: include labels show as chips on file rows (View > "Show label pills" hides them), with a label filter and, for quality reports, an average-risk-per-label chart
- gslint Viewer fix: a lint report with no violations (`"files": []`) opens with the empty-state message instead of the "contains no files" error; a quality report with no files is still rejected
- gslint Viewer fix: the styled violations HTML export from the zip and single-file builds embeds Bootstrap instead of linking to a CDN
- gslint Viewer fix: chart CSV exports quote and neutralize bucket labels that start with `-` (such as `-5.0 to -4.0`), so a spreadsheet no longer reads them as formulas
- CWE ids added to more rules; `lint` and `quality` JSON add `cweDescriptions`, SARIF CWE entries add `fullDescription`, and the gslint Viewer shows it in the CWE tooltip

## 0.93.0 - 2026-12-06

- Fewer false positives and misses in about 40 rules: matching is by resolved type, declaration, parameter types or exact argument instead of a name, a spelling or a source line
- `zip-slip` reports once per function, on the line where the entry name reaches a file path
- `ser00g-unsafe-deserialization`: an `ObjectInputFilter` only protects the stream it is set on
- Rule API: new helpers `LocalScopes.isReassigned`, `RuleUtils.argumentsByParameterName` and `GuardAnalysis`; the `RuleUtils` unwrap helpers and `isThrowable` are public
- `unguarded-log-call`: `if (other.DebugEnabled) { log.debug(..) }` is now reported - the check must be on the logger the call uses, so `settings.DebugEnabled` does not count either
- `wrong-null-guard-operator`: also reports a null check that comes after the access, as in `pet.Name == "Rex" && pet != null`
- `prefer-safe-navigation`: no longer suggests `?.` when something that can run code, such as a call or a property read, sits between the null check and the use, or when the check comes after the use
- gslint Viewer: the Violations view filters on a `Files` row and a `Rules` row, each with an include box and a `not` box
- gslint Viewer: the Violations file filter matches paths only, and the search box clears when entering or leaving that view
- gslint Viewer fix: the Violations status line no longer says "top N" while "All files" is on

## 0.92.0 - 2026-12-04

- New command `counts`: raw line, marker, type, method, maxima and test counts as flat per-file JSON, grouped by `--init-src-root label=path` 
- `quality` and `coverage` fix: functions and properties with no visibility keyword count as public
- `quality` and `coverage` fix: with `--jacoco-report`, just creating an object counted as one tested method, which overstated test coverage
- `quality` fix: a class the JaCoCo report measured but where no method ran shows 0% instead of no data
- `lint`, `quality`, `outline`, `counts`, `duplicate` and `coverage` print one stderr hint when types are unresolved, naming `--additional-jars-file`, `--init-src-root` and `--additional-default-packages`
- gslint Viewer: report provenance shows the tool name from the report (`metadata.tool`, or the SARIF driver name) instead of always "gslint", plus the engine version for wrappers
- gslint Viewer: SCM links and the violations HTML export use the report's `scmPath` again instead of always falling back to `file`
- gslint Viewer: vendored Alpine.js updated to latest 3.17.x, Chart.js to 4.6.x and Bootstrap to 5.3.x

## 0.91.0 - 2026-11-30

- `--bundled-stubs javax-servlet,jakarta-servlet` resolves common Servlet API types from built-in stubs when the real jar is missing (a real jar wins)
- `--config` is repeatable and every command that takes `--include` accepts it; keys are flag names (`min-tokens=60`), a later file wins and a typed flag replaces the files' value
- `--set key=value` and `key+=value` (in a file or `--set`): switch off a flag a file switched on, or add to a list instead of replacing it
- `lint --config` files now also apply keys that match a lint flag (`format`, `exclude`, ...); `rule.*` and the legacy keys keep their meaning
- `skip-rules` in a config file keeps the letter case of a custom rule class name (`com.example.MyRule` was lowercased and could not be loaded)

## 0.90.0 - 2026-11-25

- New rule `jdk-clock-read` (off by default): `new Date()`, `Calendar.getInstance()`, java.time `now()`, JVM-backed `Clock` factories and `System.currentTimeMillis()` read into a date
- `quality --fan-in-inheritance` copies only callers that dispatch through the type (not constant, field or static readers) and skips behavior-free ancestors
- `quality --include-inherited` fix: counts only supertypes in the scan set (`methodCount` and `testCov` can drop)
- `quality --include-inherited-exclude` and `--fan-in-inheritance-exclude` leave out chosen types by name glob (e.g. `*Constants`)
- `quality` removed `--cache-file`: it skipped files found isolated on the previous run, so they vanished from the report, the lint findings and the gates
- `quality --auto-risk` keeps `--rule-risk` points (and `--rule-risk-max`) and JaCoCo coverage and now scores like a run without it apart from the denominators
- `quality --format json` reports the rule-point ceiling as `max` of the `ruleRisk` breakdown entry instead of 0
- `quality --risk-threshold` counts files before `--limit`, so the verdict no longer depends on `--limit` or `--sort`
- `quality --jacoco-report` fails with exit 1 when the report is missing, unreadable or not a JaCoCo report, instead of warning and scoring without coverage
- `quality` counts an unresolved type once per source line (`new Missing().go()` was 3 refs)
- `quality` no longer crashes or reports a wrong row when two files define the same type: the later file is skipped with a warning naming both
- `quality` names unreadable source files in an "Unreadable files" block, and fails before writing any report or baseline when none can be read
- `QualityService.execute` throws `IllegalStateException`, not `IllegalArgumentException`, for an argument error raised after the analysis has started
- `quality --format dot` and `ascii` run every gate (risk threshold, `--fail-on-unresolved`, ...) and write the extra `--output` targets they used to skip; `dot` and `ascii` also work as `--output` formats (`--output dot:graph.dot`)
- `quality`, `outline` and the other commands that parse no longer end the run on a file nested too deeply for the Gosu parser
- `outline`, `coverage`, `constants` and `doctags` refuse a run in which a class holds another file's source

## 0.89.0 - 2026-11-22

- `outline` is more complete: classes nested any depth, enum `as` auto-properties, implicit constructors, effective visibility on every member
- `outline` constants: a factory call gives a `value` only for a known factory (`List.of`, `Arrays.asList`, Guava `Immutable*`), and loggers are excluded by resolved type, so a `String LOG` now appears in `byConstant`
- `outline` copes with awkward input: an empty file becomes a `class: null` placeholder and unreadable files are listed in `metadata.outlineRun`
- `outline` embedding: `OutlineService` throws instead of ending the JVM and `analyze` returns the document without writing it
- Outline SQLite loader: `truncations` has a `byConstant` row for a constant whose readers `--max-callee-refs` cut
- `duplicate` reports skipped files and the functions it left out, and survives a very deeply nested file instead of ending the run
- `duplicate` and `quality --duplicate` now share one detector, so an algorithm chain behaves the same in both: each stage narrows the one before, and a pair found by several stages is reported once, by the last
- `duplicate` `vector` defaults to `--similarity 0.95` (also for `quality --duplicate`) and bounds group detail so a very large group cannot run out of memory
- `duplicate --algorithm hash` is stricter: operators, `true` against `false`, variable binding patterns and block structure now matter, while a consistent rename still groups; groups are labeled "same structure (names and constants ignored)" and the SARIF rule is "Same-Structure Function Body" (SARIF fingerprints change)
- `duplicate` output: a property accessor appears under its property name, `--dump-canonical` honors `--format json`, and `--show-snippet` stops at the function's last line
- `DuplicateService.run` returns a `DuplicateReport` without exiting the JVM, and `DuplicateConfig.Builder.customAlgorithms` registers a `DuplicateAlgorithm` by name
- `quality --format md` is built around the top-N table: legend, Risk score formula, extra metrics and `jq` examples for the JSON report (hide with `showJqExamples=false`) in closed `<details>` blocks
- `quality --format md` heading carries the scan totals with rounded counts, and the note under the table explains the `~` on the test-method estimate
- `quality --format md` with `linkFiles` links the MaxCc cell to the line of the most complex function (plain when that function is inherited or has no line)
- `quality --print-jq-examples` prints the examples for the JSON report (the same text as the Markdown report's jq block) and exits
- `quality` no longer counts test classes as missing tests when `--test-class-pattern` names them (`missingTestCount` used the default `Test` suffix only)
- `quality` default columns show MaxCc instead of AvgCc in the text, CSV and Markdown reports (Markdown also adds Lines)
- `quality --format md` footer opens with an "About this analysis" note (static analysis, not a test run), naming the active `Branding` product
- `quality --format md` new key `showCycles` (default true); false hides the circular-dependency list
- `quality --format md` new key `linkFiles` (off by default; needs `--scm-base-url` and `--scm-commit-hash`) links File cells and single-file FanIn/FanOut cells to the SCM host, with `linkStyle=root-relative` and `scmProvider` to shape the link
- `quality --auto-risk` together with `--rule-risk` logs a warning: the rescore drops the rule-risk points
- `lint --format md` and `quality --format md` share their Markdown helpers, so a fix to one reaches the other

## 0.88.0 - 2026-11-19

- Fewer false positives across three dozen rules: matching is by resolved type or declaration instead of simple name or source line
- Rules that read source text handle comments, strings and continuation lines correctly
- Two dozen rules now also check constructor bodies and some field initializers
- A class-level `@SuppressWarnings` now silences the file-level rules (`long-line`, `max-ncss`, `file-header`, `hidden-unicode` and others)
- `cls01g-readonly-reference` and `cls01g-public-reference-field` skip immutable value types; new key `immutableTypes` adds more
- Corrected messages and advice for `duplicate-delegate`, `indexed-removal`, `integer-division-to-floating` and `null-to-empty-string`
- New config keys, all off by default: `switch-default` `allowCoveredEnumSwitch`, `too-many-comparisons` `ignoreNullChecks`, `too-many-args` `checkConstructors`
- `quality --format md` new key `sectionMarkers` (off by default) wraps each section in `<!-- BEGIN:id -->` / `<!-- END:id -->` comments
- gslint Viewer: SCM links and the standalone violations HTML export use a file's repo-relative `scmPath` and no longer add `scmPathPrefix` to it, which doubled the source-root folder (`src/src/Foo.gs`)

## 0.87.0 - 2026-11-15

- New rule `loop-runs-once`: a loop whose body always ends in `return`, `break` or `throw` on its first pass
- New rule `setter-ignores-value`: a property setter that never reads its value parameter
- New rule `unused-loop-index`: a for-each `index` or `iterator` variable the body never reads
- New rule `unused-private-parameter` (off by default): a parameter of a private function that nothing reads
- New rule `unused-local` (off by default): a local variable that is declared and never mentioned again
- New rule `redundant-uses`: a `uses` that duplicates an earlier one or names a type already in scope by default
- New rule `exception-not-thrown`: `new SomeException(...)` written as a statement without `throw`
- New rule `self-argument-call`: `x.equals(x)`, `list.addAll(list)` and similar calls that pass their own receiver
- New rule `typeof-equality` (off by default): `typeof x == Foo`, where `x typeis Foo` is usually meant
- New rule `wrong-null-guard-operator`: `x != null || x.foo()`, `x == null && x.foo()` and a dereference inside `if (x == null)`
- New rule `enhancement-chain-simplify` (off by default): `where(c).first()`, `.Count` and `.HasElements` have `firstWhere`, `countWhere`, `hasMatch`
- `dead-null-check` no longer flags a check on a local that an anonymous class assigns; `prefer-safe-navigation` no longer suggests `?.` for a bare property read
- SARIF: `--sarif-customizer <class>` (lint, quality, complexity, duplicate) and `LintHook.sarifCustomizer()` let embedders edit rules, artifacts, results and the run before the report is written
- The `commandLine` in JSON and SARIF reports now echoes only an allowlist of flag values (numbers, formats, built-in rule tokens); paths, patterns, class names and URLs are redacted
- `Branding.activate(...)` lets a wrapper set its name and version once; SARIF, SCAI, report metadata, the `init-config` header and gate blocks follow it 
- A non-constant `@SuppressWarnings(...)` argument no longer causes a rule error and exit 1
- `--scm-base-url` strips `user:token@` credentials from the URL before writing links; `ssh://` and `git://` remotes become `https://`
- `lint --config` and `astdump --file` accept a file outside the working directory and the source roots
- The JSON writer now writes Sets and arrays as JSON arrays (they used to come out as a `toString()` string) and rejects null or non-String map keys with a clear error
- The JSON reader rejects a number beyond double range such as `1e999` instead of reading it as `Infinity`
- Improved escaping of Markdown output for the `quality` command and of SARIF `message.text`
- `quality`, `coverage` and `outline --cross-file` no longer crash on a dependency chain of several thousand types
- `quality --fan-in-inheritance` now follows interfaces and the whole ancestry, no longer passes a subclass's own call to its parent on to a sibling, and no longer changes the `--max-unresolved-pct` denominator
- `quality`, `coverage` and `outline --cross-file` now use the first definition when two source roots define the same type and log a warning; the graph used to keep a mix that depended on root order
- `quality` no longer aborts with `offset beyond the text` on a class that overrides only a property getter whose superclass declares the setter
- `outline` `byCallee` and `byConstant` omit `line` when the outer and a nested class both declare the caller's method name, instead of pointing at the wrong method
- `outline`: inner classes carry `supertype`, `interfaces` and their own line span; classes and members carry `annotations`; `javadoc` gains `summary` and a capped `text`; `byMember` callers list the `sites` (lines) of each reference 
- Add missing keys to `--rule-config help`
- Outline SQLite loader is easier to use cold: a categorized `cookbook` with runnable examples and multi-step `playbooks`, plus a `glossary` that describes every table and column inside the database
- Outline SQLite loader: loads interfaces, enhancements, typed members, parameters, constants, annotations, doc text, unresolved types and parse failures, with new views for member metrics, blind spots, duplicates, overloads, packages, library types and cycles
- `xxe-unsafe-factory` now also checks SAXParserFactory, XMLInputFactory, TransformerFactory and SchemaFactory and reads the value, so existing code can get new findings (including `setFeature(FEATURE_SECURE_PROCESSING, false)`)

## 0.86.0 - 2026-11-10

- `lint` and `quality` no longer stop on compiler errors by default (0.84 did, and rejected code that compiles when dependencies were missing); `--fail-on-invalid-source` (advanced, needs a complete classpath) restores the stop
- `quality --fail-on-parse-error` works again: files Gosu produced no class for are skipped, listed after the report, and make the run exit 1
- `--fail-on-unresolved`, `--max-unresolved` and `--max-unresolved-pct` count one missing class once
- `--fail-on-unresolved` now catches a missing class named only in a feature literal

## 0.85.0 - 2026-11-09

- New `doctags` command extracts tags such as `@issue` from doc comments into JSON, CSV, text or Markdown
- New `closed-resource-return` rule flags returning the variable a `using` block declares, since the caller receives it already closed
- A `LintHook` `ABORT` now stops the run for real and marks it aborted: no rules run in two-pass mode, `lint` exits 1, and JSON gains `aborted` / `abortReason` (schema 1.1), and `--write-baseline` refuses to write from an aborted run
- Invalid flag combinations (`--shape-cache-file` without `--enable-shape-fallback`, a missing source root) now stop every command instead of being swallowed by the argument-parsing retry
- Hook flags are now `--lint-hook` and `--outline-hook`; `--consumer` and `--consumers` are removed
- `LintService.execute` and `QualityService.execute` throw on invalid input or rejected source and return only the outcome of an analysis that ran
- `unused-uses` no longer hides an unused import whose name starts another import's (`Iterator` beside `List` and `ListIterator`), and runs in one pass instead of one per import
- a command-line `--generated-marker-scan-lines` now beats the config-file key (the file value used to win silently)
- Comment parsing is now one shared reader behind `outline`, `complexity`, `quality` and the `comment-density`, `max-ncss`, `file-header`, `blank-line-before-else` and `undocumented-complex-function` rules
- `duplicate --algorithm winnow` is faster: a rare-hash prefix filter finds candidate pairs, so functions sharing a long common prologue no longer take seconds; groups of equal weight now list in source order
- `unguarded-log-call` with `allowCheapArgs` no longer flags a log call that leaves default parameters unset (`log.debug("x", :extra = ctx)`)
- `prefer-stringbuilder` and `err03g-sensitive-exception-exposure` match `StringBuffer` and `PrintStream` by resolved type, not by name, so a domain class such as `StringBufferRegistry` no longer matches
- `print-stack-trace` also flags `e.printStackTrace()` when the catch parameter's exception class is not on the classpath
- `redundant-condition` no longer goes silent on constant conditions such as `if (MAX > 0)` in a class that also has a member whose type is missing from the classpath
- `dead-assignment` no longer reports `var s = EMPTY` (a constant `""`, `0`, `false` or `null`) as a dead assignment in a class that also has a member whose type is missing from the classpath
- `final-type-bound` reports class-level findings at the class declaration line instead of line 0
- `constants` no longer drops a constant because "log" appears in its type name or initializer (`DEFAULT_CATALOG`, `LOGIN_PAGE`); only logger types are skipped, as in `logger-static`
- Added support for Gosu 1.18.14

## 0.84.0 - 2026-10-31

- New `hidden-unicode` rule flags bidirectional controls, invisible characters, and raw control characters that make code display differently from how it compiles
- `lint` and `quality` stop on definite compiler source errors while missing dependencies remain analyzable
- `--prune-baseline` removes absent findings only for fully evaluated file/rule pairs in lint and quality
- `quality --lint` reports rule errors in diagnostics and JSON and exits 1 after writing reports
- `format-arg-count` and `date-time-format` trace literal writes by local declaration across lambda scopes
- `null-return` and `identity-return` exclude returns owned by lambdas and anonymous classes
- `too-many-returns` and `exception-swallowed-in-finally` exclude deferred callable exits
- `--baseline` and violation invalidation preserve the resolved-type count used by `--max-unresolved-pct`
- File discovery sorts each directory or glob pattern by path, so file order is the same on every OS
- `lock-not-in-finally` matches releases to acquired receivers, including nested finally cleanup without counting reentrant holds
- `foreach-modify` distinguishes fields on different objects and permits nonstructural element replacement with `List.set()`
- `res00g-not-in-using` skips resources it does not own, such as `response.Writer` or `System.out`; add more with `extraOwnedSources`
- `tomap-no-merge` checks resolved `java.util.stream.Collectors` receivers so unrelated domain methods stay clean
- `format-arg-count` checks the `String.format(Locale, pattern, ...)` overload, such as `String.format(Locale.ROOT, "%s %s", a)`
- `--rules`, `--rules-only-custom` and `--enable-rules` accept a custom rule by class name even when its `@RuleToken` differs
- `quality --format csv` neutralizes cells a spreadsheet would run as a formula, such as a path starting with `=`
- Text, IntelliJ and Markdown output write bidi, invisible and line-separator characters as visible `\uXXXX` escapes
- gslint Viewer: CSV exports quote embedded `"` correctly and neutralize spreadsheet formulas from report values
- gslint Viewer: SCM base URL, unresolved-type counts and violation line numbers from a report are now escaped before display

## 0.83.0 - 2026-10-29

- New `unused-uses` rule flags a `uses` statement whose type name never appears elsewhere in the file (wildcard and `Foo#*` imports are skipped)
- New `pure-result-unused` rule flags a bare call whose returned value is thrown away, such as `s.trim()`, `date.plusDays(1)` or `list.orderBy(...)` (`sort` sorts in place and is fine)
- New `mutable-static-field` rule (off by default; enable with `--enable-rules`) flags a non-final `static var`, such as `static var _retryCount : int`; UPPER_SNAKE names stay with `mutable-constant`
- New `catch-throwable` rule flags a `catch` of exactly `Throwable` or `Error` unless it ends by rethrowing or wrapping the caught exception
- New `equals-self-comparison` rule flags `this == o` inside `equals(Object)` (in Gosu `==` calls `equals()`, so any other object recurses until the stack overflows; use `===`)
- New `incompatible-equality` rule (off by default; enable with `--enable-rules`) flags `==` / `!=` the compiler rejects, such as `String == Integer` or `int == null` - built for code that has not been compiled yet
- New `missing-override-modifier` rule (off by default; enable with `--enable-rules`) flags a method or property accessor that replaces an inherited member, or implements an interface method, without `override`
- New `static-member-via-instance` rule (off by default; enable with `--enable-rules`) flags a static property or field read through an object, such as `inst.COUNT` (static method calls are not covered)
- New `redundant-cast` rule (off by default; enable with `--enable-rules`) flags a cast that changes nothing, such as `s as String` (a cast that picks an overload or a `var` type is left alone)
- New `java-style-cast` rule flags a Java-style cast like `(String) o`; the Gosu cast is `o as String`
- New `self-assignment` rule flags an assignment of a variable, field or property to itself, such as `name = name` in a constructor or `this._x = this._x` (a real property written through its setter is left alone)
- New `enhancement-shadows-member` rule flags an enhancement function or property the enhanced type already has (the type's own wins, so it is never called), such as an enhancement `toString()`
- New `switch-case-fallthrough` rule flags a `switch` case that does not always end in `break`, `return`, `throw` or `continue`, so it runs into the next case
- New `constructor-calls-overridable` rule flags a constructor that calls a method a subclass could override, such as `init()` (the Gosu compiler's own warning, silent in a `final` class)
- New `empty-control-body` rule flags an `if` / `else` / `while` / `do` / `for` with no statements
- Public `UsagePrinter` and `Branding` let wrapper tools reuse the help output under their own name; "(based on gslint x.y.z)" is added automatically
- `rules`: new `run(args, writer, hook)` overload so rules registered by a `LintHook` are listed
- `--stop-after` reports a file that fails to compile as a parse error (it was counted as clean, so `--fail-on-parse-error` missed it)
- A rule that crashes on one function, constructor or field keeps its findings for the rest of the file and reports the crash as a rule error (it used to drop the whole file's findings)
- `@SuppressWarnings("gslint:<token>")` works on fields, and a class-level one also silences findings on the file's `uses` lines
- `missing-braces`: new `allowSingleLine` and `maxLength` keys let a one-line body such as `if (x == null) return` pass
- `sql-injection` / `log-injection` / `command-injection`: a domain class such as `CustomerStringFormatter.format(...)` or `QueryStringBuilder.append(...)` is no longer treated as `String.format` / `StringBuilder`
- `--turbo-parse` accepts rule weights (it refused them); serial and turbo runs now stamp severity and weight in one shared step
- Every built-in rule now declares its `typeResolution` (new `NOT_NEEDED` value for rules that never look at resolved types)
- The text report ends with a note naming the rules that are off by default (e.g. `redundant-cast`) and how to enable them; skipped when `--rules` or `--enable-rules` is used, and absent from JSON/SARIF output
- `empty-catch`: a comment now excuses only a truly empty body and only when it sits inside the braces
- `outline --cross-file --enable-shape-fallback`: the `@ExtendedType` JAR scan now runs while source files are parsed (faster on a cold shape cache; output unchanged)

## 0.82.0 - 2026-10-21

- gslint Viewer: What-if threshold spinners now match what the linter would report, show one spinner per key, and work on `quality` reports
- `max-file-size:maxSizeKb` and `max-lines:maxLines` are `int` keys (were `long`), so they get a What-if spinner; `max-file-size` rounds the size up, so 200 KB plus one byte reads "201 KB"
- `--rules` / `--enable-rules` / `--skip-rules` globs treat everything except `*` literally (`empty(*` crashed); `--rules` and `--enable-rules` now fail on a glob that matches no rule instead of linting with zero rules, as does `--rules ,` (also with `--rules-only-custom`)
- `--fail-on-unresolved` now also catches a made-up class used as a static-call target or in a `uses` line (`Missing.name()`)
- `--baseline` / `--prune-baseline` reject a file that is not a baseline, such as a SARIF or JSON report (prune used to rewrite it empty) and read a minified or re-indented baseline correctly
- `--output` / `--write-baseline` refuse to overwrite a source file, the baseline being read, or the `--config` file
- `--config` and `--additional-jars-file` read through a byte-order mark and UTF-16 (PowerShell output); a malformed `\u` escape (including non-ASCII digits) in `--config` is a configuration error
- `--rule-config key='` no longer crashes, and `hardcoded-hex-token` ignores a non-numeric `minLength` / `entropyThreshold`
- `--rule-config` / `--invalidates`: comma-separated values (e.g. `extraFeatureTypes=IFoo,IBar`) are no longer split by the argument parser, which dropped every item after the first with a "Malformed config pair" warning
- A malformed glob in `--include`, `--exclude` or `--filter-include` / `--filter-exclude`, `--sample NaN`, and `--max-unresolved-pct` outside 0-100 are one-line errors
- Source files that are not valid UTF-8 (a Latin-1 accent in a comment) are analysed, and UTF-16 files decoded, instead of being dropped
- Text and IntelliJ output show control characters in a message as visible text (`\n`, `\u001b`), so a message cannot forge a finding or drive the terminal
- SARIF `artifactLocation.uri` is percent-encoded (spaces, `#`, `%`, non-ASCII)
- A custom `--formatter` that throws ends the run with exit 1 and a message, and one that never flushes no longer loses its output
- `outline --print-sqlite-loader --output <folder>` no longer replaces an empty folder; the SQLite loader refuses a document without `schemaVersion`
- `reflection-use`: now flags `java.lang.Class.forName(...)` and `Class.forName(...)` inside a static function (a type-literal receiver was missed)
- `no-base-to-string`: no longer flags a call on a class whose superclass is missing from the classpath (it may override `toString()`)
- `thread-primitives`: a local with an inferred type is reported once, where the thread is created, and `var t = Thread.currentThread()` is no longer flagged
- `duplicate-delegate`: two different delegate interfaces that are both missing from the classpath are no longer reported as duplicates
- `indexed-removal`: flags `remove(i)` only on a resolved `java.util.List` (was any receiver, so a missing type was flagged)
- `raw-type`: no longer flags a field whose type argument is missing from the classpath
- `indent-alignment`: skips a block the parser could not recover (e.g. after an anonymous class on a missing supertype)
- Source files that start with a UTF-8 BOM are no longer parsed as an empty class (every rule reported them clean), and a lone-CR line ending no longer reports every violation on line 1
- File discovery keeps the order the `--include` patterns were given in; with several patterns the report order, parse order and `--stop-after` picks used to change from run to run
- `quality --format md` honors `--columns` and lists only the 15 riskiest files by default (`maxRows`, 0 = all), trims paths to the last 5 segments (`pathDepth`)
- `outline --minify`: writes the JSON with one line per file outline and per cross-file index entry, about 40% smaller and a third faster for jq to read
- `outline --print-sqlite-loader`: prints the bundled SQLite loader script, so a jar-only user needs no unzip
- `outline` SQLite loader: hook-added `index.by*` nodes load into `index_extra` as JSON, with `custom_index_nodes` / `custom_index_entries` cookbook recipes
- `outline --cross-file` adds `index.byMember`: each member's callers by exact id, so overloads are kept apart; `byCallee` is unchanged
- `outline --cross-file`: methods and properties list the supertype members they override in `overrides`
- `outline`: classes with no explicit constructor get an `implicit: true` `construct()` entry (also without `--cross-file`), so `new T()` calls can be cited by id
- `astdump --resolve` adds each call's bound method or constructor, owner and argument types, in text, JSON and DOT
- `astdump` text output now groups nodes under their source line (`NN | source`) instead of `[line N]` on every row; `--verbose` is removed
- `astdump` labels operators, literals, names, types, bare calls and `new`, and shows an unresolved type as written (`com.missing.Thing (unresolved)`); new `--hide-boilerplate` hides structural boilerplate nodes in text output
- `astdump --format json` adds `offset` / `length` (exact source range) and structured `operator`, `value`, `name`, `typeName` keys beside `label`

## 0.81.0 - 2026-10-15

- `rules`: rules defined outside `org.gslint.rule` are now labelled `custom` (was `(built-in)`)
- `outline` adds a stable `id`, a drift-detecting `contentHash`, and a ready-to-quote `signature` to every member
- `outline --cross-file` adds `crossFile.externalOutbound`: the non-JDK library types a class uses, with the members it calls
- `outline` no longer lists static properties twice or emits phantom fields for `property get X : T` declarations, and reports enhancement property types instead of `void`
- `cls01g-readonly-reference` / `cls01g-readonly-array`: no longer flag `property get X : T { ... }` getters, which may already return a copy
- `complexity --metric cognitive` now scores accessors, constructors, and each overload; a flat function now scores 0 (was 1)
- `quality` / `outline --cross-file`: a reference to a nested type such as `Holder.Nested` now counts as a use of `Holder` (fan-in, test fan-in, cycles, orphans), and a file's own nested types no longer add to its fan-out
- `complexity --format json`: overloads no longer overwrite each other; a repeated name is keyed `name@line`
- New `property-getter-parens` rule (disabled by default) flags `property get X : T { ... }` getters, whose bodies static analysis cannot see; write `property get X() : T`

## 0.80.0 - 2026-10-12

- New `frozen-log-level` rule flags static fields set from a logger level check, e.g. `static var x = LOG.DebugEnabled` or a function or constructor assigning one to a static field; locals are fine
- Markdown output: `@name` handles such as `@deprecated` are now wrapped in a code span so GitHub does not turn them into mentions

## 0.79.0 - 2026-10-08

- Help output: bare `--help` now lists all commands, `help <command>` works, and each command's help states its required flags, an example and exit codes
- New `--enable-rules` flag (`lint`, `quality`) switches on rules that are disabled by default, and combines with `--skip-rules`
- New `default-charset-reliance` rule flags `String.getBytes()`, `new String(byte[])`, readers/writers and other JDK APIs that silently use the platform default charset
- New `expensive-construction-in-loop` rule (low severity) flags `SimpleDateFormat`, `MessageDigest`, `DocumentBuilderFactory` and `ObjectMapper` instances created inside a loop
- New `prefer-object-utils` rule suggests `ObjectUtils` for null-check chains; silent unless `ObjectUtils` is on the analyzed project's classpath
- New `prefer-string-utils` rule (low severity) suggests `StringUtils` for hand-written string checks like `s == null or s.isEmpty()`; it never suggests a missing/deprecated method; silent unless `StringUtils` is on the analyzed project's classpath
- `duplicate-null-check` improves detection in loops
- `nested-ternary`: now also flags a nested ternary wrapped in parentheses or hidden by an implicit type conversion; no longer flags Elvis chains (`a ?: b ?: c`)
- `res00g-not-in-using`: now covers `FileReader`/`FileWriter`, zip, socket and file-channel types; recognizes `using (existingVar)`; no longer reports locals with an unresolved type
- `complex-boolean`: no longer flags a flat chain of named flags (`a and b and not c and d and e`), up to 8 operands; new `maxBareOperands` config key sets that limit (0 turns it off)

## 0.78.0 - 2026-10-05

- New `identity-compare-on-value` rule flags `===`/`!==` on `String`, boxed numerics, `BigDecimal`, or `BigInteger` - these compare by reference, not value
- New `equals-hashcode-contract` rule flags a class that overrides `equals()` without `hashCode()` (or vice versa), or that overloads `equals()` with a non-`Object` parameter instead of overriding it
- New `unused-private-member` rule flags private fields and functions never referenced within their top-level class
- `lint`: a `StackOverflowError` in parsing or in a rule no longer ends the whole run - it is recorded as a parse error or rule error for that file, and linting continues
- `--turbo-parse`: now refused (exit 1) when combined with baselines, the fail-loud gates, or rule weights - turbo mode silently produced wrong results for these
- `OutlineHook`: new `ext(entry)` helper returns a block's insertion-ordered `"ext"` map
- `no-base-to-string`: now also flags implicit toString() in string interpolation and concatenation; abstract-class receivers are no longer flagged
- `log-injection`: request sources are now matched by type identity instead of name, so custom subtypes of `HttpServletRequest` are recognized
- `dead-null-check`: fixed false positives on fields and on locals assigned inside a lambda
- `redundant-condition`: no longer flags feature-flag conditions made only of named constants (`if (DEBUG)`); new `flagNamedConstants` config key restores that
- `redundant-condition`: no longer suggests rewriting `flag == false` / `flag != false` when `flag` is a nullable `Boolean`
- `prefer-safe-navigation`: no longer suggests `?.` where it would change the result, e.g. `foo != null and not foo.isNull()` or `foo != null and foo.Name != "x"`; now also flags safe cases it used to miss, like `foo != null and foo.Count == 0`
- `property-vs-method`: no longer flags a getter that returns another property rather than a field, or a getter marked `override`
- `floating-future`: no longer flags `.whenComplete(...)` / `.handle(...)` / `.exceptionally(...)` handlers, which observe the failure
- Added support for Gosu 1.18.12

## 0.77.0 - 2026-09-15

- `--format markdown`: new `pathSegments` config key caps displayed paths to their rightmost N segments

## 0.76.0 - 2026-09-13

- New `floating-future` rule flags a call returning `Future`/`CompletableFuture`/`ListenableFuture` whose result is discarded as a bare statement
- New `redundant-condition` rule flags always-true/always-false conditions
- New `dead-null-check` rule flags a null check that's already been settled
- New `no-base-to-string` rule flags `.toString()` calls whose receiver's resolved type never overrides `Object.toString()`
- New `switch-exhaustiveness-check` rule flags a `switch` over an enum-typed expression that covers neither every constant nor a `default` clause
- `dynamic-receiver`: detect a dynamic value being assigned into something that is not declared dynamic

## 0.75.0 - 2026-09-10

- `--format markdown`: the heading now embeds the file and rule counts inline
- `--format markdown`: fixed over-eager escaping

## 0.74.0 - 2026-09-09

- `--format markdown`: new `compact` config key - drops the per-file/per-rule headings and pipe table for a flat, one-bullet-per-violation layout
- `--format markdown`: new `collapsed` config key - wraps the summary/errors/file sections in a single `<details>` toggle
- `--rule-config`: fixed comma-separated list values (e.g. `extraFeatureTypes=IFoo,IBar,IBaz`) being truncated to just the first item
- `--additional-default-packages`: a JAR path that doesn't resolve to anything on disk now logs a warning

## 0.73.0 - 2026-09-06

- New: `--format markdown` (alias `md`) for `lint` - a GitHub/Bitbucket pull-request-comment-friendly Markdown summary

## 0.72.1 - 2026-08-23

- Docs: added COMMANDS.md, a reference page for non-`lint` sub-commands
- `NOTICE`: now accurately reflects gosu-core's dependencies with their copyright and license notices, and is copied into the JAR under `META-INF/`

## 0.72.0 - 2026-08-19

- `string-literal-arg`: fixed a false positive where a call was flagged just because a differently-shaped overload of the same name existed
- New: team-declared taint sanitizers; a same-repo function can be marked `@SuppressWarnings("gslint:sanitizes")` (rule-scoped `"gslint:sanitizes:<rule-token>"` form) to declare it as a sanitizer
- `path-traversal`: removed name-guessing sanitizer heuristic
- As always: the taint engine is a best-effort, intra-procedural heuristic, not a sound or complete analysis - a clean scan is not a security guarantee, and the fixes above narrow known gaps rather than close them entirely

## 0.71.0 - 2026-08-17

- `command-injection`, `log-injection`, `path-traversal`: descriptions updated and fixed a detection gap with Gosu property-style reads, `request.QueryString` vs `request.getQueryString()`
- Taint engine: fixed a false negative where a sink inside a sanitizer or source call's receiver went unreported, e.g. `new File(tainted).CanonicalPath` could hide the `File` constructor sink because the outer call was a recognized sanitizer
- `command-injection`: fixed a false negative where taint tracking through `List`/`Set`/`Map` receivers was silently disabled for ordinary Java collections
- As always: the taint engine is a best-effort, intra-procedural heuristic, not a sound or complete analysis - a clean scan is not a security guarantee, and the fixes above narrow known gaps rather than close them entirely
- Fixed JSON output crashing with a stack overflow on pathologically deeply-nested input; now fails with a clear error instead
- Fixed JSON output emitting invalid `NaN`/`Infinity` values for non-finite numbers
- Fixed RULES.md missed descriptions and code examples for rules with extra annotations (like the CWE mapping on the security rules)

## 0.70.0 - 2026-08-15

- Added support for Gosu 1.18.8
- Fixed test suite compatibility on JDK 18+
- Fixed some lingering formatting bugs in RULES.md generation

## 0.68.0 - 2026-08-14

- `call-in-expansion`: enhance violation detection for `this.`-qualified calls in templates
- `ambiguous-call-args`: fix parameter-name suggestions rendering as identity hashes instead of the actual parameter name
- gslint Viewer: findings for individual lint violations can be copied
- Reduced false positives by replacing name/string matching with type-identity checks in several rules
- `system-exit`: now also flags `Runtime.exit()` and `Runtime.halt()`
- `thread-sleep`: now also flags `TimeUnit.sleep()`

## 0.67.0 - 2026-08-01

- New gate `--fail-on-unresolved` (`lint` and `quality`): exits non-zero when any referenced type fails to resolve to a real type
- New gate `--fail-on-member-error` (`lint` and `quality`): exits non-zero when code calls a method or reads a property that does not exist on its receiver type - e.g. a hallucinated `OrderRepo.findByStatus()` - naming the offending member and file
- New gate `--max-unresolved <N>` `--max-unresolved-pct <P>` (`lint` and `quality`): exits non-zero when unresolved types exceeds tolerance
- `quality` gains `--fail-on-parse-error` (parity with `lint`), and its failure output now implies the `--show-parse-errors` diagnostic block so the failure is actionable

## 0.66.0 - 2026-07-23

- Fix a packaging bug that hid Gosu's built-in collection methods (`where`, `firstWhere`, `toList`, ...) from the packaged JAR
- `quality` command: new provisional `--format scai` / `--output scai:<path>` emits an unsigned SCAI v0.3 attestation

## 0.65.0 - 2026-06-28

- `outline` command better identifies enums and enhancements
- gslint Viewer: small visual improvements to landing page drop zone

## 0.64.0 - 2026-06-24

- `deprecated-usage` now flags classes/constructors

## 0.63.0 - 2026-06-22

- New `deprecated-usage` rule flags calls to or reads of `@Deprecated` methods and fields on any receiver, including interfaces
- `deprecated-override` and `deprecated-usage` add a `checkGosuDeprecated` rule-config option (default `false`)
- Improve ability for `quality` command to be embedded in other applications

## 0.62.0 - 2026-06-14

- Add SARIF export support for embedded lint violations in `quality` command
- `quality` risk scoring defaults to _fileLines_, _methodCount_, _maxCc_, _fanOut_, _fanIn_, ...

## 0.61.0 - 2026-06-08

- `quality` command's CSV output now supports `--columns` to better control output 
- `outline` command now has symmetry for its `crossFile.inbound/outbound` fields 

## 0.60.0 - 2026-06-07

- gslint Viewer: enhance violation card drag-and-drop functionality and added collapse/expand support to smaller HTML exports
- gslint Viewer: SARIF 2.1.0 files are now accepted as violation baselines alongside native gslint baseline files
- `outline` command adds `crossFile.extends` and `crossFile.implements` edges
- New `--baseline-name` flag for `lint` and `quality`: embeds a human-readable label in the file
- Make it easier for downstream systems to participate in the command line typo "did you mean?" flow
- Explained that the single-file gslint Viewer tool should not be edited, it is a convenience artifact from the multi-file version 

## 0.59.0 - 2026-06-03

- Baseline file format: entries now use `gslintHash/v1` and `gslintHash/v2` keys; new top-level `files` section maps SHA-256 file hashes at write time
- Baseline file format: embedded `_doc` block explains the format inline so the file is self-documenting in a text editor or pull request diff
- New `--prune-baseline` flag: removes stale baseline entries whose violation no longer appears in the current scan while preserving entries for files outside the scan scope
- `gslintHash/v2` (position-based fingerprint) is shared between SARIF output and baseline files
- `outline` command constant extraction now covers collection, map, and native-array literals (in addition to scalars)
- `outline` command constant extraction now unwraps recognized factory calls to capture the wrapped literal's `value`
- `outline` command constant extraction now recovers qualified enum/constant references as their source-level name instead of dropping them as non-literals
- `outline` command constant extraction now degrades gracefully when the constant's type is off the classpath (ErrorType)
- `outline` command emits `valueElementsDropped` and `valueTruncated` counters for collection/map/array constants

## 0.58.0 - 2026-06-01

- `outline` command `crossFile.outbound` entries now include a `calls` list of method names invoked on each target type
- `outline` command new `--cross-file` mode emits top-level `byCallee` and `byConstant` lookup tables
- `outline` command new flags `--max-neighbor-refs` (default 20) and `--max-callee-refs` (default 50) cap list sizes in cross-file output
- `--rule-severity rule=level` shorthand for `--rule-config rule:severity=level`; overrides a rule's severity without writing a full config block
- `--rule-weight rule=0.0` shorthand for `--rule-config rule:weight=0.0`; overrides a rule's severity without writing a full config block
- `--rule-weight rule=0.0` assigns a numeric weight to a rule's violations and emitted in TEXT, JSON, and SARIF output
- New `--output` flag for the `lint` command: write to multiple outputs at the same time  
- New `init-config` that generates a commented `config.properties` file that a user can more easily edit

## 0.57.0 - 2026-05-31

- New rule `exception-message-check`: flags `e.getMessage().contains("...")` and similar patterns that couple code to opaque exception message text
- New rule `missing-newline-at-eof`: flags source files that do not end with a newline character
- `hardcoded-ip-address`: second-pass identifier check suppresses false positives when an identifier ends in a hex letter
- `identity-return`: property writes on a parameter (`param.Prop = value`) now count as a modification
- `outline` command embeds configuration in JSON report metadata
- `outline` command correctly includes `type` information for file fields

## 0.56.0 - 2026-05-30

- Improved support for dollar-prefixed methods
- Improved recovery from edge cases in `debug-only-catch`, `empty-catch-block`, `empty-finally-block`, `regex-compile-in-loop`
- `string-literal-arg` supports custom types that should be used instead of `String`
- gslint Viewer: scatter chart supports `violationCount` as a plot axis; clicking a data point opens the file-detail modal
- gslint Viewer: scatter chart "Suggested pairs" dropdown ranks axis pairs by correlation strength and double-outlier density
- SARIF formatter: internal severity levels (`critical`, `high`, `medium`, `low`, `info`) now map to valid SARIF 2.1 values (`error`, `warning`, `note`)
- Complexity command: lambda decision points are included by default (`includeLambdas=true`)
- `RuleScanner` JAR scan now appends `/` to the package path prefix to prevent matching sibling packages with a common prefix
- `Main` command dispatcher searches all args for a recognized sub-command name instead of requiring it to be `args[0]`
- `inj00g-string-query`: confidence-tier model - HIGH (known JDBC type), MEDIUM (dynamic or unresolved+SQL-tokens), LOW (suppressed)

## 0.55.0 - 2026-05-27

- Report title is editable within gslint Viewer 

## 0.54.0 - 2026-05-26

- `lint` and `quality` commands gain `--report-title` to embed a human-readable title in JSON report metadata
- gslint Viewer: Violations view can be exported to a self-contained HTML file
- gslint Viewer: severity badges (when severity data is present), CWE tooltips, and a "show rule descriptions" toggle in the Violations view
- SARIF output now emits `versionControlProvenance` (repository URI + commit hash) and `invocations` (command line, end time) from report metadata
- SARIF output now emits a run-level CWE `taxonomies` component and per-rule CWE `relationships`
- `JsonFormatter` now emits a `schemaVersion` field (currently `1.0`) as the first key so consumers can version-gate before parsing

## 0.53.0 - 2026-05-25

- New `--additional-jars` argument to pass simpler configuration details on command line
- `lint` and `quality` commands can embed SCM configuration in JSON report metadata
- gslint Viewer: try harder to optimize performance of filtering `metricValue` based Violations
- `bit-shift` rule has optional support to allow bit shifting in `hashCode`

## 0.52.0 - 2026-05-24

- `lint` command gains `--scm-commit-hash` flag to embed git commit hash in JSON report metadata
- `JsonFormatter` now emits `scmPath` field when it differs from `file` path to help with SCM link reconstruction
- Better heuristics when applying Rules via `lint` vs `quality --lint` 
- gslint Viewer: SCM link settings now include optional "Path prefix" and "Ref / branch" fields for source-root-relative paths
- gslint Viewer: Rules dropdown in Violations panel is hidden when only one rule fired (nothing to toggle)
- gslint Viewer: try harder to summarize total number of violations
- gslint Viewer: what-if threshold feature for `--rule-config` settings
- gslint Viewer: the CLI preview panel now works for lint-only reports and emits the `--rule-config` flags for active what-if overrides as a single argument 
- Custom rules can advertise their own `--rule-config` keys surfacing their thresholds in JSON reports and the viewer
- `too-many-comparisons` is now a registered configurable rule (`maxComparisons`)
- Shared the lint-config snapshot builder between the `lint` and `quality` commands so both emit identical rule-config metadata

## 0.51.1 - 2026-05-23

- gslint Viewer: refine filtering for lint-only reports
 
## 0.51.0 - 2026-05-23

- `lint` and `quality` commands now emit a `lintConfig` block in JSON output recording the resolved active/skipped rule sets
- `JsonFormatter` and `QualityJsonFormatter`: `ruleDescriptions` now contains only rules that actually fired
- Renamed the HTML quality viewer from "Rescore" to "gslint Viewer"
- gslint Viewer: `hasLint` now treats presence of a `lintConfig` block as sufficient to show the Violations tab
- gslint Viewer: Violations view can bypass the Top N cap to surface rules sitting on low-risk files 
- gslint Viewer: new lint-config modal (accessible via "lint config" link in the Violations toolbar) shows the active rule set
- gslint Viewer: ability to view output from `lint` outside of `quality`
- gslint Viewer: performance improvements for `lint` violations 

## 0.50.0 - 2026-05-20

- `hardcoded-hex-token`: tries harder to skip legitimate identifier-style literals
- gslint Viewer: file-detail modal now shows the full violation list after arrow-key navigation between files
- gslint Viewer: "Top unresolved types" drill-down opens SCM line links in a new tab with `noopener noreferrer`
- gslint Viewer: Violations view "Rules" dropdown gains an A-Z / Display order sort toggle
- gslint Viewer: "Trim by risk score" renamed to "Trim files" with grouped radio options and a new "Remove files with 0 violations"

## 0.49.0 - 2026-05-20

- `lint` command now supports baseline files to record known violations and suppress them in future runs
- `quality`: more parameter values are validated up front rather than after the analysis pass
- `--additional-jars-file` entries may now point at a directory tree of loose `.class` files (in addition to `.jar` files)
- `format-arg-count` recognizes more ways to pass parameters to `String.format`
- gslint Viewer: include more information about unresolved types
- gslint Viewer: improve accuracy of lint rule display 

## 0.48.0 - 2026-05-18

- Experimental support for standalone (single file) gslint Viewer
- New hook in `OutlineHook` to listen for when all files have been outlined

## 0.44.0 - 2026-05-17

- New rule `precision-loss-narrowing-cast`: flags narrowing casts and implicit coercions to int/Integer from wider types that silently lose precision
- Reduce implementation details from `RULES.md`

## 0.43.0 - 2026-05-16

- `outline`: fixed `--skip-trivial-members` misclassified short predicate functions (e.g. `return s.contains("x")`) as trivial
- New hook in `OutlineHook` to listen for when all files have been parsed

## 0.42.0 - 2026-05-13

- New rule `reusable-object-static`: Flags non-static class fields whose type is a well-known reusable object
- `outline`: `--skip-trivial-members` omits pass-through methods and property accessors from the per-class function/property blocks
- `outline`: new `OutlineHook` SPI in `org.gslint.spi` for attaching custom metadata to the JSON output
- `outline`: new `--consumer` / `--outline-hook` CLI flag, mirroring the lint side, for loading hook FQCNs from the classpath.

## 0.41.0 - 2026-05-11

- New rule `hardcoded-uuid`: flags string literals matching canonical 8-4-4-4-12 UUIDs or 32-char compact hex
- New rule `stack-trace-in-template`: flags `${ex.StackTrace}` / `${ex.getStackTrace()}` inside string templates
- New rule `void-in-string-template`: flags `void`-returning calls inside `${}` interpolations
- Rewrote `hardcoded-hex-token`: now scans inside each literal for high-entropy runs over the base62 / base64-URL alphabet
- `quality`: new `--filter-metric` flag for post-compute metric filtering (repeatable; syntax `factor<N`, `factor>N`, `factor<=N`, `factor>=N`; AND semantics)
- `outline`: new `--skip-trivial-members` (with `--trivial-max-lines`, default 3) to omit pass-through methods and property accessors
- gslint Viewer: dismissible "Filtered report" banner when the loaded JSON has fewer files than `summary.totalFiles` (e.g. after `jq` post-processing)
- gslint Viewer: applied auto-risk presets now appear in the Preset dropdown as `Auto-risk P{pct}` (or `Auto-risk` if any New D was manually edited)

## 0.40.0 - 2026-05-10

- gslint Viewer: presets now store and apply floors, denominators, Files-panel column order, and Factors-panel row order
- gslint Viewer: CLI command factor order matches the current Factors-panel row order
- gslint Viewer: Auto-risk calibration modal rows respect the current Factors-panel row order
- gslint Viewer: scatter chart hover tooltip shows the X- and Y-axis display names alongside raw values 
- gslint Viewer: package view "Top-down" toggle in the Min/pkg island - regroups files at Path depth
- gslint Viewer: factor list no longer shows a horizontal scrollbar when a factor's contribution is a negative two-digit percentage
- gslint Viewer: clicking the weight spinner from positive through 0 to negative no longer hides the row mid-click
- gslint Viewer: filter count `(X of Y)` next to the search box now shows on slim reports too
- gslint Viewer: pre-flight rejection of JSON files containing a single line longer than 5 MB
- `--risk-weights` is now a complete declaration: unlisted factors are zeroed rather than left at their defaults
- New `CweMapping` to map Rules to Common Weakness Enumeration items
- Refactored detection and recovery from `ErrorType` across several rules
- Updated security rules to use `REQUIRED` type resolution and added warnings for unresolved types
- Improved auto-risk calculations with above-floor filtering and adjusted percentile handling for suggested thresholds
- Added dynamic receiver handling to taint analysis rules and examples

## 0.39.0 - 2026-05-07

- gslint Viewer: add option to render compact type names 
- gslint Viewer: auto-risk calibration feature

## 0.38.0 - 2026-05-06

- gslint Viewer: SCM line links in the File modal's Lint violations table and in the Violations panel
- gslint Viewer: SCM commit hashes truncated to 12 chars in URLs for shorter, more shareable links
  gslint Viewer: blame-at-HEAD link (↻ icon) next to violation line numbers 
- gslint Viewer: rule description tooltip on the "By rule" cards in the Violations panel
- gslint Viewer: Top N and min/max risk filters now apply to the Violations panel
- gslint Viewer: Load file action moved into the ⋮ dropdown; drag-and-drop remains the primary path
- gslint Viewer: File modal Risk Breakdown and Function Complexity tables now share a row (30 / 70 split) 

## 0.37.0 - 2026-05-06

- `quality` report metadata now carries `commitHash` to more precisely identify source of data
- gslint Viewer: virtual scrolling for the Files table - renders only visible rows (~30) instead of all rows, eliminating freeze on large datasets
- gslint Viewer: risk distribution bars are clickable to apply a max-risk filter
- gslint Viewer: loading indicators and improved drop-zone parsing logic
- gslint Viewer: modal caching and chart canvas styling improvements
- gslint Viewer: violations view with per-rule filtering for exploring lint counts alongside quality metrics

## 0.36.0 - 2026-05-04

- `quality`'s `--auto-risk <percentile>` runs after `--filter-exclude`
- gslint Viewer: new charts for Risk vs delta quadrant, Pareto risk, factor selectivity charts
- gslint Viewer: min risk filter added to filter low-risk files from the display
- gslint Viewer: experimental support for automating tool using Node/Playwright
- gslint Viewer: add support for displaying lint violations 
- Do not echo entire help text when bad cli argument is detected

## 0.35.0 - 2026-05-03

- General improvements to rescore HTML tool for `quality` output

## 0.34.0 - 2026-05-02

- Continuing to explore rescore HTML tool for `quality` output
- Refactored `docGap` from low-is-good to high-is-good `docCov` (est Documentation Coverage) to match `testCov` (est Test Coverage)

## 0.33.0 - 2026-05-02

- Experimental support for MaD (Models-as-Data) data files
- Many improvements to taint analysis although the current design is deprecated
- Exploring what-if re-scoring for `quality` output

## 0.32.0 - 2026-04-27

- Experimental support for intraprocedural taint engine for flow-sensitive local-variable tracking
- New violation invalidation filter: allows one rule's findings to suppress another rule's violations at the file level
- Enhancement property getter bodies now properly resolve the enhanced type enabling ~50 rules to analyze enhancement getters correctly (with `--try-harder`)
- Cyclomatic Complexity calculator now scans constructors
- New `command-injection` rule: flags tainted parameter flows to `Runtime.exec(...)` and `new ProcessBuilder(...)`
- New `sql-injection` rule: flags tainted parameter flows to `Statement.execute*` and `Connection.prepareStatement` methods
- New `log-injection` rule: flags untrusted HttpServletRequest data flowing to logging methods
- New `path-traversal` rule: flags tainted parameter flows to file operations like `File` constructor and `Paths.get()`
- New `forbidden-extension` rule: flags classes that directly extend SPI-sealed or final Java base classes
- New `forbidden-types` rule: flags usage of unsafe type declarations
- New `hardcoded-crypto-key` rule: detects cryptographic keys hardcoded in source
- New `null-cipher` rule: flags `Cipher.getInstance("NoCipher")` and similar unsafe cipher specifications
- New `file-write` rule: detects unsafe file write operations
- New `insecure-tls` rule: flags insecure TLS/SSL configuration
- New `jackson-default-typing` rule: detects unsafe Jackson `enableDefaultTyping()` calls
- New `system-property-env-scope` rule: flags unsafe system property and environment variable access
- New `zip-slip` rule: detects zip file extraction vulnerabilities
- New `err03g-sensitive-exception-exposure` rule: flags sensitive information exposure in exception messages
- New `ser00g-unsafe-deserialization` rule: detects unsafe deserialization patterns

## 0.31.0 - 2026-04-20

- New `insecure-random` rule: flags `new java.util.Random()` and recommends `SecureRandom` for security-sensitive randomness
- New `xxe-unsafe-factory` rule: flags `DocumentBuilderFactory.newInstance()` when `setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, true)` is not applied before parser creation
- Fix edge cases when generating RULES.md 

## 0.30.0 - 2026-04-19

- New `annotated-base` rule to flag classes that have a specific base class annotation
- `quality`: `--columns help` now shows a Kind column (metric/label) and per-column Notes; max columns increased from 10 to 15

## 0.29.1 - 2026-04-19

- Try harder to recognize intra-class call graphs as positive testing

## 0.29.0 - 2026-04-19

- New `static-concurrent-map` rule: flags `static ConcurrentHashMap` fields with no `remove`/`clear`/`removeIf` call
- New `static-map-forbidden-type` rule (configurable): flags `static` Map fields whose key or value type matches a configured forbidden type pattern
- `quality`: `testRatio` now includes reachable private methods from public entry points (preventing well-encapsulated classes from being penalized)
- Gosu default module name now resolved via `IExecutionEnvironment.DEFAULT_SINGLE_MODULE_NAME` instead of hardcoded `"root-0"`

## 0.28.0 - 2026-04-18
 
- Experimental support to emit Gosu `.class` files
- Casual progress on `quality` and `--jacoco-report <path>` flag
- `quality`: new `--verbose` flag adds extended per-factor formula explanations after the risk table
- `quality` JSON: `summary.filePipeline` now includes `totalLines` and `totalBytes` aggregated across all analyzed files 
- `quality` JSON: `summary.factorHealth.factors` now omits disabled (weight=0) and bonus (weight<0) factors
- `quality` JSON: usage records emitted by `--usages` now include an optional `"via": "reflectUtil"`
- Small rendering improvements to `svg-heatmap` and `svg-riskbar` 

## 0.27.0 - 2026-04-17

- Experimental support for incorporating linter rule violations into `quality` command's risk scoring and reporting
- `quality`: new reports for scatter,histogram,heatmap,riskbar,chord,treemap,sankey,arc
- `quality`: new `--usages` flag to include per-site usage records (call sites, field reads/writes, type references) for each dependency in JSON output
- `quality`: new `--report test-roi` view ranking untested public functions by blast radius (fan-in scope) to prioritize where to add tests

## 0.26.0 - 2026-04-15

- New `--inconsistent-usage` flag for the `constants` command: flags functions that reference a constant *and* hardcode the same literal value elsewhere in the body
- `constants` command: reject `--magic-literals` + `--inconsistent-usage` upfront instead of silently ignoring `--inconsistent-usage`
- `constants` command: `--limit` is now a pure display trim - summary header still reflects every constant that passed the real filters
- `constants` text output adds a "(showing top X of Y)" line when `--limit` truncates the displayed list
- `constants` JSON output: new `--group-by file` shape that groups usages by file with per-file aggregates
- `constants` JSON output: new `--unused-only` shape that emits a flat `unusedConstants` array (name, type, value, declaredAt)
- `--format` is now declared per-command so each command can list the formats it actually supports in `--help`
- Cross-flag validation: `--enable-shape-fallback` requires `--additional-jars-file`, and `--shape-cache-file` requires `--enable-shape-fallback`
- `lint`: source-root validation now runs after the config file is merged, so a config-file-supplied `--init-src-root` no longer trips the "required" check
- `lint`: improved validation on `--show-snippet` values
- `quality`: risk score is no longer hard-capped with values from default report, cap now scales with `--risk-weights`
- `quality`: `--risk-weights` / `--risk-floors` no-effect warning now suppressed when any output is JSON (risk fields are always present in JSON regardless of `--report`)
- More rules now declare `typeResolution = HELPFUL` so the runner can warn when type resolution is degraded for them
- New `too-many-comparisons` rule to flag things that don't fit within `complex-boolean`

## 0.25.0 - 2026-04-13

- New `constants` command to detect use of hardcoded constants across a codebase
- Improve `float-equality` rule to allow null checks
 
## 0.24.0 - 2026-04-12

- New `--report align-testing-effort` view for the `quality` command: ranks tested files by a TestEff metric (test effort vs. complexity weighted by blast radius)
- New JSON fields `privateCallMap` and `entryPointScope` on every file: intra-class call graph and per-public-function scope score for downstream tooling.
- New `--format-config riskBreakdown=true` for the `quality` command: per-file risk factor breakdown (top 15) with 7-slot mini-bars showing earned vs headroom per factor
- `duplicate` footer now shows lines of code scanned and runtime settings
- New `--skip-group-path-regex <regex>` flag for the `duplicate` command: drops any group when a file's path matches the pattern
- Try harder to suggest typo fixes for arguments
- New experimental rule `misspelled-function-name`: flags string literals that appear to be a misspelling of the function name
- Add glob support to `--function` for `duplicate`
- Embed more Feature Vector details in `duplicate` JSON output for better downstream analysis
- Allow user to control how Feature Vector deals with variables during comparison (to focus more on structure): cap or include them as-is 
- Experimental `--tune` support for `duplicate`'s Winnowing algorithm kgram size to help determine optimal window size

## 0.23.0 - 2026-04-10

- Many improvements to `duplicate` text output
- `duplicate` command new flags: show-snippet, min-copies, limit, show-footer, format sarif, output format:path, min-complexity, complexity-metric
- `duplicate` text output now shows only the column for the metric selected by (`cyc` or `cog`) to conserve horizontal space; JSON and SARIF continue to emit both
- `duplicate` JSON output adds a `weight` field on each group so downstream tools can re-sort without recomputing severity
- `quality` command: `testFanInBonus` floor fix - the first test caller is now the baseline; only additional test callers beyond the first earn the bonus
- `--limit` is now a pure display trim in both `duplicate` and `quality` commands: aggregate sections still reflect every group/file that passed the real filters

## 0.22.0 - 2026-04-10

- Try harder to calculate `factorHealth` and note it may work best with more than 50 files
- Row numbers added to all text-format quality report tables (`--format text` only) 
- `quality` JSON output adds `scoringConfig` block (weights, denominators, floors)
- `extremes` JSON output helps summarize report without other tooling
- `Untested` count in the quality report footer no longer includes Test classes

## 0.21.0 - 2026-04-09

- Pre-flight filter validation: `--filter-include`/`--filter-exclude` patterns are checked against resolved files before analysis begins to exit early
- New `--auto-risk <percentile>` flag for the `quality` command: computes risk-factor saturation thresholds from the codebase itself
- New `--risk-denominators` flag for the `quality` command (advanced): manually override saturation ceilings per factor
- New `--risk-floors` flag for the `quality` command: per-factor floor values that create a dead zone below which a factor contributes zero risk
- New `--output` flag for the `quality` command: write to multiple outputs at the same time
- New `--format none` option suppresses primary stdout output (useful with `--output` for file-only workflows)
- `factorHealth` warnings now include current value and a suggestion
- `factorHealth.varianceContribution` JSON legend expanded to explain practical interpretation
- `QualityTextFormatter` risk formula display is now dynamic - reflects custom weights and denominators instead of hardcoded values
- High-risk threshold now scales automatically with custom `--risk-weights` - defined as two-thirds of the total max, snapped to the nearest multiple of 5
- `quality` JSON output adds `highRiskThreshold` to the summary object

## 0.20.0 - 2026-04-08

- New `duplicate-branch-code` rule flags if/else branches with identical or near-identical code blocks
- New `--risk-weights` flag for the `quality` command to override risk factor weights
- New `--format csv` output for the `quality` command
- Try harder to render `FactorHealthAnalyzer` sparklines

## 0.19.1 - 2026-04-08

- Try harder to fix `gw.lang.enhancements` filtering

## 0.19.0 - 2026-04-08

- New `--test-class-pattern` flag for `quality` and `coverage` commands: custom regex to identify test classes for better direct coverage attribution
- Display names for array-typed dependencies now show the element type (e.g. `Foo`) instead of `Foo[]`; generic parameters are still preserved
- Fix `gw.lang.enhancement` implicit-type filter to use the correct package `gw.lang.enhancements` (with trailing `s`)
- `FactorHealthAnalyzer` sparkline characters use literal Unicode instead of escape sequences

## 0.18.0 - 2026-04-08

- `quality` fan-in is now split into production and test callers: `fanIn` counts only non-test callers, `testFanIn` counts test-file callers separately
- New `testFanInBonus` risk factor: each distinct test file calling into a class reduces risk (up to -5 pts at 5+ test callers)
- `quality` JSON output adds `testFanIn` and `testFanInTypes` fields; `fanIn`/`fanInTypes` now reflect production callers only
- Dependency extraction now normalizes FQNs by stripping array brackets and generic parameters for dedup/counting, but preserves parameterized forms (e.g. `List<String>`) in `fanOutTypes` for display
- Dependency extraction filters out bare package tokens, intermediate namespace segments, and `gw.lang.enhancement.*` built-in enhancements from coupling metrics
- Property accessor functions (prefixed with `@` in Gosu) are now correctly matched during tested-method lookup in `quality` risk scoring
- `TypeShapeIndex` logs duplicate `@ExtendedType` FQNs when the same class appears in multiple JARs
- 
## 0.17.2 - 2026-04-07

- Gosu version updated from 1.18.5 to 1.18.7
- New `new-in-expansion` rule flags object allocation (`new`) inside `${}` template expressions
- New `call-in-expansion` rule flags direct function calls inside `${}` template expressions
- New `format-arg-count` rule flags `String.format()` calls where placeholder count does not match argument count
- New `logger-string-arg` rule flags logger fields whose initializer passes a string literal instead of a class reference
- New `string-literal-arg` rule flags string literals passed to methods that also accept a feature literal for compile-time name validation
- New `constant-branch` rule flags conditionals whose condition references configured constants (discovery tool)
- New `log-entry-exit` rule flags trace/debug entry and exit log calls at function boundaries
- `duplicate` command gains intra-function duplicate region detection via `DuplicateRegion`
- `quality` and `coverage` commands gain `--shape-cache-file <path>` for `@ExtendedType` shape index
- `quality` command gains `--prewarm-cache-file <path>`: auto-generated type preload order
- Fields and properties are now included in indirect test coverage resolution for `quality` command
- Dependency extraction now covers property getters/setters, field initializers, constructors, and `this()`/`super()` delegation to improve accuracy of coverage and fan-out counts
- `quality` and `coverage` commands gain `--cross-file-depth <n>` flag for cross-file indirect test coverage propagation (default 0, off)

## 0.16.0 - 2026-04-06

- New `hardcoded-ip-address` rule that flags string literals containing a hardcoded IPv4 or IPv6 address
- New `embedded-tab-in-string` rule to detect when string literals contain embedded tab characters instead of backslash-t
- New `empty-finally` rule to flag `try` blocks with an empty `finally` clause
- New `future-get` rule to flag calls to `get()` on `Future`/`CompletableFuture` without a timeout, which can cause unbounded blocking
- Experimental `quality` reports (`api`, `maintenance`, `inheritance-groups`) to show things that don't belong in default `risk` report
- Speed up sort within `quality` command when there are multiple source roots
- `quality` command gains `--cache-file <path>` for a persistent isolated-file skip cache
- `quality` text formatter footer now prints additional notes educating users on relevant CLI settings
- `duplicate` command gains `--dump-canonical` / `--dump-normalized` flag: prints the normalized token representation

## 0.15.0 - 2026-04-05

- Include tool metadata in JSON formatted output
- `quality` command now embeds lint rule violations
- Internal change from `System.out` to `Writer`
- Simplified formula for `quality` risk score and prepare for future weight customizations

## 0.14.0 - 2026-04-04

- Improved `reflection-use` rule to also recognize Gosu's `ReflectUtil`
- Added `FINEST` log message noting that even with support for `ExtendedType` there are still known limitations with static analysis
- `quality` command can recognize `ReflectUtil` calls during metric collection 
- Post-output filtering on `quality` command so many files can be inspected then only user controlled files can be displayed
- Small performance improvements to `duplicate` command
- `rule-config help` shows more available options for built-in rules that support configuration

## 0.13.0 - 2026-04-04

- Initial support for `ExtendedType` to detect Gosu+Java hybrid types

## 0.12.0 - 2026-04-03

- New `coverage` sub-command - dedicated per-file testability/coverage report with complexity-weighted scoring, separate from the `quality` command's risk-focused dashboard
- New `java-final-override` rule flags Gosu methods that override a `final` Java method
- New `deprecated-override` rule flags Gosu methods that override a `@Deprecated` Java method
- New `deep-inheritance` rule flags classes with deep superclass chains or too many direct interfaces (configurable: `maxDepth=5`, `maxInterfaces=5`)
- New `synchronized-override` rule flags Gosu overrides that silently drop synchronization from a Java `synchronized` method
- `coverage` resolves indirect test coverage via superclass template method traversal (same Gosu AST + ASM bytecode paths as `quality`)
- `quality` command now resolves indirect test coverage for abstract base class structured code
- `quality` text output prints a summary note when indirect coverage is resolved (e.g., "3 method(s) across 2 file(s) resolved as indirectly tested via superclass template methods")
- `quality` command gains `--report coupling` view: fan-out, fan-in, instability, cycles, orphans with coupling-focused summary
- `quality` command gains `--report documentation` view: undocumented complex functions, documentation potential, hotspots with doc-gap summary
- `quality --sort` now defaults to the report type's natural sort (fanout for coupling, docpot for documentation, risk for the default report)

## 0.11.0 - 2026-04-02

- New `final-type-bound` rule flags generic type parameters that extend a `final` class
- `quality` JSON output adds `fanOutTypes` and `fanInTypes` - sorted lists of the actual type FQNs behind the `fanOut`/`fanIn` counts
- `quality` JSON output adds `testCoverageMap` - per-test breakdown mapping each test FQN to the sorted list of methods it calls on the analyzed type
- `quality` JSON output adds `docPotentialBreakdown` - per-function decomposition of `docPotentialReduction`, mapping each function key to its reducible complexity points

## 0.10.0 - 2026-04-02

- New `print-stack-trace` rule flags `e.printStackTrace()` calls that bypass the logging framework
- New `float-equality` rule flags `==`/`!=` on `float` or `double` values where rounding makes exact equality unreliable
- New `hardcoded-hex-token` rule flags long, high-entropy hex literals that look like hardcoded secrets or tokens
- New `hardcoded-line-separator` rule flags `"\n"`, `"\r"`, and `"\r\n"` literals; use `System.lineSeparator()` instead
- New `insecure-tls-trust` rule flags `HostnameVerifier` and `X509TrustManager` implementations that commonly disable TLS validation
- New `lock-not-in-finally` rule flags `lock()` calls whose matching `unlock()` is missing from the `finally` clause
- New `manual-stream-copy` rule flags `read()`/`write()` copy loops; prefer `InputStream.transferTo()`
- New `null-to-empty-string` rule flags `str != null ? str : ""` patterns that can be replaced with `str ?: ""`
- `regex-bad-pattern` adds two ReDoS checks: ambiguous alternation in quantified groups (e.g. `(cat|catch)+`) and three or more chained wildcards (e.g. `.*foo.*bar.*baz.*`)
- `field-order` gains a `collapse-violations` option (default `true`) that folds multiple out-of-order fields into one violation; set to `false` for the original one-per-field behavior
- `complex-boolean` violation messages now say `maxOperators` instead of `maxComplexity`, matching the actual config key
- `quality` instability now excludes test-file inbound edges; including them artificially deflated instability for well-tested classes
- `quality` JSON output adds `functionComplexity`, `untestedFunctions`, and `untestedPublicFunctions` per type
- Text formatter snippet mode clusters overlapping violation windows into one shared code block instead of repeating the same lines
- SARIF output now emits `logicalLocations` (enclosing class and method) on each result
- SARIF output now emits `partialFingerprints` (`gslintHash/v1` content-based, `gslintHash/v2` ordinal-based)
- SARIF rule entries now include `defaultConfiguration` (level + rank) so downstream tools can filter by severity without parsing result levels

## 0.9.0 - 2026-04-01

- Large refactor of `quality` command to better support weighted factors
- New `exception-as-string` rule flags explicit `e as String` casts on Throwable subtypes
- New `inline-collection-call` rule flags method calls made directly on an inline collection/map
- `complexity` command correctly filters when `--explain` is present
- `date-time-pattern` tries harder to detect patterns in Strings passed to formatter classes, not just the immediate constructor
- Add `--rule-config help` to match `--format-config help` for showing available options for rules that support configuration

## 0.8.0 - 2026-03-31

- Initial support for Graphviz DOT formatter for `quality` and `astdump`
- New `field-order` rule ensures fields are above constructors
- New `max-function-lines` tracks the number of lines in a function (default 75)
- `--format-config help` shows available options for built-in formatters
- Excluded files in log messages appear with relative paths and are bumped down to the `FINER` log level
- Add support for importing jar files from folders for `--additional-jars-file` to match common classpath behavior
- Remove dashes from "did you mean" output to simplify display
- Allow `--additional-jars-file` to load a directory of _.class_ files
- Multiple `--init-src-roots` now add their files in a predictable order

## 0.7.0 - 2026-03-30

- New `long-line` rule flags source lines exceeding a configurable character limit (default 150)
- New `--additional-default-packages` flag registers implicit packages, no `uses` statement needed
- Reduce false "resolves outside declared source root" warnings
- `quality` command now excludes `.gst` template and `.gsp` program files from analysis since they lack meaningful type and dependency structure
- `quality` command has experimental support for `--generate-type-order` and `--type-order` to load types in an optimized order before analysis
- `complexity` command now computes and displays effective (documentation-adjusted) scores per function
- `intellij` output format for `complexity` command hints at how documentation can reduce effective scores
- `sample` parameter allows (deterministic) quick scans for `lint` and `complexity`
- Minor formatting improvements when arguments are misspelled

## 0.6.0 - 2026-03-29

- New `prefer-safe-navigation` rule flags null-guard `if`/`else` chains that can be replaced with Gosu's `?.` safe-navigation operator
- New `static-hashmap` rule flags static `HashMap`/`LinkedHashMap` fields; prefer `ConcurrentHashMap` for thread safety
- New `nested-ternary` rule flags ternary expressions whose then- or else-branch is itself a ternary; use `if`/`else` instead
- New `debug-only-catch` rule flags catch blocks containing only `log.debug()` or `log.trace()` calls - often silent in production, equivalent to empty catches
- New `comment-density` rule (opt-in) flags files whose comment-to-code ratio falls below a configurable minimum (default 10%) when the file has at least a configurable number of code lines (default 20)
- New `max-ncss` rule (opt-in) flags files exceeding a configurable non-commenting source statement count (default 500); blank and comment-only lines are excluded
- New `undocumented-complex-function` rule flags functions whose cyclomatic complexity exceeds a configurable threshold (default 10) and have no Javadoc comment
- `block-parameter-ignored` now supports an `allowTypes` configuration option to suppress false positives for known framework callbacks
- `complex-boolean` now also flags complex boolean expressions inside `return` statements, not only inside `if`/`while` conditions
- `duplicate-condition` now also detects duplicate conditions across `switch` `case` branches in addition to `if`/`else-if` chains
- `empty-catch` now recognizes catch blocks containing only debug/trace log calls as effectively empty; `debug-only-catch` handles the detailed reporting
- `foreach-index-arithmetic` detection broadened to cover more index arithmetic patterns used as collection offsets
- `indent-alignment` detection improved for mixed indentation and continuation-line edge cases
- `missing-braces` detection improved to distinguish brace vs. non-brace styles more accurately, reducing false positives
- `raw-type` violation messages now include a human-readable type-parameter placeholder (e.g., `<E>`, `<K, V>`, `<T1, T2, …>`) to guide the fix
- `redundant-block-code` edge case handling improved for nested and chained blocks
- `rethrow-catch` now suppresses intentional pass-through rethrows where a narrower exception type is rethrown before a broader catch can wrap it
- `unguarded-log-call` no longer flags log calls whose arguments are simple numeric literals or String constants that are always cheap to evaluate
- New `intellij` output format for the `complexity` command emits results in the compiler-diagnostic format recognized by IntelliJ's output filter
- `complexity --format intellij` shows a `[doc:X, cov:Y/Z]` comment-coverage tag per function (Javadoc presence + inline comment ratio); disable with `--format-config showCommentCoverage=false`
- `complexity --format intellij` supports `colorScheme=dark|light|none` and `sort=score|location` options
- Text formatter gains a `countsOnly` mode (`--format-config countsOnly=true`) that prints per-rule violation counts without individual violation lines
- Text formatter gains a `topOffenders=N` option that lists the top N most-violated files under each rule summary
- Violation summary in text output is now sorted alphabetically by rule token for consistent, diff-friendly output
- New `CommentAnalyzer` measures per-function Javadoc presence and inline comment density; used by the `complexity` command and new comment rules
- New `CommentPreParser` pre-scans source text to build a line-by-line comment/code map before AST parsing; used by `CommentAnalyzer`, `comment-density`, and `max-ncss`
- New `ErrorTypeUtils` centralizes detection and reporting of unresolved types across all rules, replacing ad-hoc checks
- `SuggestionUtil` added: when an unknown rule token or CLI flag is typed, gslint now suggests the closest valid alternative using edit distance (e.g., `emtpy-catch` - did you mean `empty-catch`?)
- Typo suggestions now also apply to unrecognized CLI flag names, not just rule tokens
- `help` and `--help` now work consistently regardless of argument order on all sub-commands
- Improve `quality` command to estimate complexity reductions if documentation existed
- `--file-threads` removed: the Gosu type system's global lock prevents parallel parsing; sequential parsing is always used
- Initial support for registering default `uses` packages
- Gosu runtime initialization time is now logged at startup to distinguish slow startup from slow analysis

## 0.5.0 - 2026-03-26

- New `quality` command analyzes code metrics including maintainability index, cyclomatic complexity, lines of code, and dependency patterns
- `complexity` command now supports SARIF output format for IDE integration
- New `ambiguous-call-args` rule detects method calls with same-type arguments in the wrong order
- New `anonymous-class` rule warns about anonymous inner classes that can be replaced with lambdas
- New `blank-line-before-else` rule flags `else`/`else if` separated from the closing `}` by blank lines
- New `consecutive-log-calls` rule detects two or more consecutive same-level log calls that should be merged
- New `file-header` rule checks for required file headers or license information
- New `indent-alignment` rule detects inconsistent indentation across the codebase
- New `nested-ternary` rule detects ternary expressions whose then/else branch is itself a ternary; use if/else blocks instead
- New `package-naming` rule enforces lowercase package naming conventions
- New `prefer-stringbuilder` rule recommends `StringBuilder` over `StringBuffer` for better performance
- New `reflection-use` rule detects reflection-based type access that could break with code refactoring
- New `regex-bad-pattern` rule identifies regex patterns that are invalid or inefficient
- New `regex-compile-in-loop` rule detects regex compilation in loops (performance anti-pattern)
- New `regex-simplifiable` rule flags regex patterns that can be simplified
- `foreach-modify` improved with better detection of bypass patterns and edge cases
- `missing-braces` improved how it detects different styles of braces vs non-braces
- Complexity calculations significantly enhanced with better accuracy for nested structures
- Complexity metrics now include detailed breakdowns by calculation method (cyclomatic, cyclomatic-no-lambdas, cognitive)
- `ComplexityExplainFormatter` provides detailed scoring breakdown for each complexity metric
- Improved complexity detection for lambda expressions and nested control flow
- Rules now have consistent access to import declarations via a new `processUsesStatements()` hook in the BaseRule framework
- Duplicate detection improvements: builder patterns now correctly ignored to reduce false positives
- Rules can now define tiered severity levels based on metric thresholds (e.g., note/warning/error based on complexity scores)
- Severity ranges for rules now consistently passed through SARIF formatter for better IDE warning/error classification
- `RuleUtils` added with common rule operations to improve code reuse across rule implementations
- Files are now submitted to the thread pool in largest-file-first order to improve parallel processing load balancing
- Log level prefix now consistently appears before logger class name for improved readability
- `GosuFileResolver` now uses `GosuClassTypeLoader.ALL_EXTS_SET` for file extension matching instead of a hardcoded list
- Include pattern handling improvements for edge cases in file globbing
- `ProgressLogger` refactored for consistent progress tracking across duplicate detection and quality analysis

## 0.4.0 - 2026-03-22

- Added `CollectRule` base class to simplify ~20 Rules that inspect variables, constructors, functions

## 0.3.0 - 2026-03-22

- Optimized happy paths in `--try-harder`
- Submit largest files first during parallel processing
- Log improvements: identify slowest files, move level in front of logger name

## 0.2.0 - 2026-03-21

- Version is now read from an embedded resource instead of being hard-coded
- New `duplicate` sub-command detects duplicate code blocks across files using multiple algorithms (canonical hash, feature-vector, and Winnowing); replaces `duplicate-code` rule
- `complexity` command gains `--limit N` to show only the top N most complex functions
- `diagnose` sub-command verifies Gosu runtime initialization and type resolution without running lint rules
- `astdump` sub-command documentation and output examples expanded
- `rules` sub-command now lists all discoverable rules including any custom rules loaded via `--consumer`
- Deprecate `--pattern` in favor of `--include` and `--exclude` glob filters
- `GosuFileResolver` scans glob patterns in parallel
- `--file-threads` now validated to the range 1–16; values outside this range are rejected with a clear error message
- Additional JARs on the classpath are now picked up for type resolution, allowing rules to resolve types from external libraries
- Line numbers reported for violations inside property getter bodies are now correct (previously offset by the number of lines preceding the getter)
- Custom rule configuration via `--rule-config` (inline) and `--config` (file) now has end-to-end test coverage
- `foreach-index-math` rule detection logic enhanced with broader coverage of index arithmetic patterns
- New rule for detecting process builder command injection vulnerabilities: `process-spawn`
- All formatters (text, JSON, SARIF, complexity, AST dump) now output file paths relative to the current working directory instead of absolute paths
- Ability to register custom output formatters or extend the built-in ones via the `LintHook` API
- Integration tests added for the LintHook lifecycle (custom hook registration, rule injection, result consumption)
- Internal classes reorganized into `registry`, `report`, and `runner` sub-packages (no impact on CLI behavior)
- `RULES.md` and `COMPLEXITY.md` are auto-generated from source code annotations along with violations and complexity metrics

## 0.1.0 - 2026-03-19

- Initial release to _gslint-releases_ repo
- Future releases will be published in a more traditional manner with source/tests published to a _gslint_ repo, _gslint-releases_ is a quick way to make an early preview available
- Many things are still in development but the tool is functional and can be used to lint code; expect breaking changes!
- Coming soon: auto-generated `RULES.md` and `COMPLEXITY.md` files
