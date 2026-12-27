# Other Commands

`gslint` ships as a single JAR with several sub-commands, dispatched by `Main`. `lint` (see [README.md](README.md)) is the default and primary command. This page briefly covers the others.

Each command has its own set of arguments, distinct from `lint`'s. Run `java -jar gslint.jar <command> --help` to see the full flag list for any command.

All commands accept `--include`/`--src-root` the same way `lint` does, unless noted otherwise. Within each section, commands are ordered from most to least commonly reached for.

## Config files

Every command that takes `--include` (`lint`, `quality`, `outline`, `duplicate`, `complexity`, `constants`, `coverage`, `doctags`, `emit`) also takes `--config <file>...`, and the flag can be repeated. A config file is a plain `.properties` file whose keys are that command's flag names without the dashes: `min-tokens=60` means `--min-tokens 60`. Keep the files in the repository (for example under `gslint/`) and run from the repository root: relative paths in values mean "from the working directory", exactly as typed on the command line. Use forward slashes in paths (`C:/proj/src`): a `.properties` file reads a backslash as an escape, so `C:\proj\src` loses its separators (a warning says so).

```properties
# gslint/common.properties - shared by every command
src-root=src/main/gosu
include=src/main/gosu
exclude=**/generated/**,**/*Test.gs
rule.long-line.maxLength=140
acme.team=payments
```

```properties
# gslint/duplicate.properties - this command only
algorithm=winnow
similarity=0.9
min-tokens=60
skip-fluent=true
format=none
output=json:build/gslint/duplicate.json
```

```bash
gslint duplicate --config gslint/common.properties gslint/duplicate.properties
```

This runs as if you had typed `--src-root src/main/gosu --include src/main/gosu --exclude ... --algorithm winnow ...`. With `--log-level CONFIG`, one line per key says what it became.

**Layering and precedence (highest first).**
1. A flag typed on the command line replaces the files' value for that flag, lists included: `--include src/a/Foo.gs` lints only that file even though `include=src/main/gosu` is in a file, and `--min-tokens 40` replaces `min-tokens=60` without a "given twice" error.
2. `--set key=value` entries, applied after every file, in the order given.
3. The files, later over earlier: a later file replaces an earlier file's value for a flag (`include` and `pattern` are the same flag).

**`--set` and `+=`.** A flag typed on the command line cannot switch off something a file switched on (`--usages` takes no value), and it replaces a whole list. `--set` covers both: `--set usages=false` switches the flag off, and `key+=value` adds to a list instead of replacing it.

```bash
gslint quality --config gslint/common.properties gslint/quality.properties --set usages=false
gslint lint --config gslint/common.properties gslint/lint.properties --set "exclude+=**/scratch/**"
```

`+=` also works inside a file, so a personal file layered last can extend the team's lists (`exclude+=scratch/**`). Inside one file the plain `=` entry applies first, then the `+=` entries. An empty value (`format=`) emits nothing, so a later layer can clear a setting. `--set` takes the same keys as a file except `rule.*` and the lint-only keys below, which a file supplies.

**Keys.**
- A key that matches a flag of the command is applied. A list flag takes the whole value as one comma list (`exclude=a,b`), or numbered entries (`invalidates.1=...`, `invalidates.2=...`) when an entry contains a comma.
- A switch takes `true` or `false`; any other value is a warning and is ignored.
- `lint` keeps its older keys: `rule.<rule>.<key>=value`, `skip-rules`, `skip-path-patterns`, `init-src-roots`, `generated-markers`, `generated-marker-scan-lines`. They keep their meaning (they add to the command line's values and are never turned into flags). `quality` reads the same keys for its lint pass. On every command but `lint`, `init-src-roots` becomes `--src-root` entries, relative to the file's folder.
- A flag of another command in a shared file is skipped quietly. Keep only keys that mean the same thing for every command in a shared file: `limit`, `format`, `output` and `show-snippet` exist in several commands with different meanings, so they belong in the per-command files.
- A key with a dot that is not `rule.*` (for example `acme.team`) belongs to a wrapper and is skipped. An unknown key gets a warning with a suggestion (`mintokens` - did you mean `min-tokens`?) and the run continues.
- `config`, `set` and `help` inside a file are ignored with a warning.
- A value cannot start with `@` (it would be read as an argument file) or be `--`.

**Argument files (`@args.txt`)** work exactly as before. For now, use either an argument file or `--config`, not both. A run with an argument file cannot use `--set` or a config file that sets flags (the command line cannot be read until the argument file is expanded, so the files' settings cannot be layered correctly); it is refused with a message that says to move the argument file's contents into a config file. The one exception is a config file that adds no flag: on `lint`, a config file that holds only `rule.*` and the legacy lint keys adds no flag, so it still works next to an argument file; on `quality` the same holds for `rule.*` and `skip-rules`. The Windows wildcard recipe (`--rules manifold*`) is easier in a config file (`rules=manifold*`), which never passes through `java.exe`.

**Safety.** No command writes over one of its own config files: `--output`, `--write-baseline`, the output directories of `outline` and `emit`, and `--shape-cache-file` are checked against every `--config` file, and the run stops before writing. Argument files (`@args.txt`) are not part of that check, so do not name one as an output: it would be overwritten.

**Reports** show the command line as typed (`--config [file]`); the files' contents are not copied into a report.

The commands that take no source roots (`rules`, `init-config`) and the single-file tools (`astdump`, `diagnose`) have no `--config`.

**Embedding gslint.** Call the services (`LintService`, `QualityService`, ...). Bad input is an `IllegalArgumentException`, a failing environment (a report that cannot be written, a runtime that cannot start) an `IllegalStateException`, and a source file the compiler rejects an `InvalidSourceException` (with `--fail-on-invalid-source`, and always for `doctags`). `outline --print-sqlite-loader` and `quality --print-jq-examples` exist on the command line only. A tool that only adds flags to the gslint command line passes a `CommandExtension` to `Main.run` and needs none of the routes below; the README has a complete example. Otherwise there are three routes, depending on how the code builds its arguments:
- It parses a command line with its own JCommander: call `ConfigFileExpander.expand(command, argsPrototype, argv)` (without it the flag keys in a `--config` file are silently ignored), parse `getArgs()`, and, when its command line held an `@file` token, call `ConfigFileExpander.checkArgumentFileRun` after the parse, as `Main` does. The result also carries the notes and warnings (nothing is logged for you) and the keys no gslint flag used.
- It fills an arguments object itself: `ConfigFiles.newArgs(DuplicateArgs::new, sources)` returns a fresh object with the sources applied, so the wrapper's own assignments afterwards win (a list it appends to keeps the files' entries, a list it replaces does not). A source is a file or a `Properties` object the wrapper holds, for example defaults bundled in its own jar (`ConfigSource.of(name, props)`, put first so a team's file overrides it). Keys with a dot that are not `rule.*` (`acme.team=payments`) come back as unclaimed keys, so the wrapper reads its own settings from the same file.
- It fills the arguments by hand and adds sources to `configSources`: every service applies their flag keys such as `min-tokens` first and warns about a key nobody uses, as the command line does. A field the wrapper changed keeps its value, a field still at its default takes the file's value, and a list gets the file's entries first. `LintService` and `QualityService` also apply the `rule.*` entries and `skip-rules` (for custom rules too).

**Findings as objects.** `LintService.analyze(args[, hook])` runs the same rules, filters and gates as `lint` but prints nothing and writes no file. The `LintResult` holds the `LintReport`, the exit status, the text of a failed unresolved-type gate and the number of stale `--baseline` entries. Output options (`--format`, `--output`, `--formatter`, `--write-baseline`, `--prune-baseline`) are ignored. Build new arguments for each call, because settings from config files are merged into the object. `OutlineService`, `CountsService`, `DocTagsService` and `DuplicateService` have an `analyze` too.

**Lists and errors for embedders.** `RulesService`, `InitConfigService` and `DiagnoseService` write what `rules`, `init-config` and `diagnose` print to a `Writer` you pass. `LintService.getAllRuleConfigKeys()` lists the rule settings as `RuleConfigKey` objects. `CommandErrors.describe(e)` turns an exception from any service into the line the command prints, with control characters escaped.

## Labeled includes: `--include label=pattern`

A label names what an include pattern brings in, so a report can say which slice of the selection a file came from. It is descriptive only: the same files are analyzed, in the same order, with or without labels.

```bash
gslint quality --src-root src --format json \
  --include pets=src/petstore/pet/**/*.gs pets=src/adoption/**/*.gs vets=src/petstore/vet/**/*.gs src/petstore/util/**
```

- **Syntax.** The text before the first `=` is a label when it uses ASCII letters, digits, `_`, `.` and `-` and starts with a letter or digit (case-sensitive). Anything else stays a plain pattern exactly as before, so `src/k=v/**` and `pets =src/**` are plain patterns. `unassigned` and `Total` are reserved; an empty label (`=src/**`) or an empty pattern (`pets=`) is an error. Spaces after the `=` are trimmed, like spaces around a plain value. A folder whose own name has `=` before any slash (`team=a/**`) is read as a label: write `./team=a/**`.
- **One label on several patterns** forms one group: repeat the prefix on each pattern. A label belongs to its comma piece only: `pets=a/**,b/**` labels `a`, not `b`.
- **One label per file, first match wins.** A file matched by several patterns takes the label of the first in command-line order, or none when that first pattern has no label. Filtering on a label therefore misses files an earlier pattern claimed. For overlapping slices, put the narrower pattern first under a combined label: `--include api-sensitive=src/api/**/secure/** api=src/api/**`.
- **Output.** Every JSON entry that names a file gets `"includeLabel"` (left out for unlabeled files; diagnostic entries under `metadata`, such as `timing.slowestFile` and outline's `outlineRun` failures, and quality's duplicate `otherFiles` list are not labeled), and `metadata.includes` lists the labels: `[{"includeLabel": "pets"}, {"includeLabel": "vets"}]`, each once, in order of first appearance. A run without labels writes neither. SARIF, IntelliJ, CSV and SCAI output carry no label. Labels work in config files and `--set` (`include=pets=src/petstore/**`); the backslash warning for config values does not look past a label, so write `pets=C:/proj/src`, not `pets=C:\proj\src`.
- **`--record-patterns`** also writes the patterns themselves: `metadata.includes` gets one `{"includeLabel", "pattern"}` object per pattern (unlabeled patterns too, without `includeLabel`), as typed after the comma split and without surrounding spaces, absolute paths included, and `metadata.excludes` lists the `--exclude` patterns. It is off by default because the recorded command line redacts paths (`--include [path]`) and reports get shared. `emit` writes no report, so it accepts labels and the flag and ignores them.
- **Summary tables.** In a labeled run the `lint` and `quality` text and markdown reports add a "Files by include label" table, with a `(unlabeled)` row for files no labeled pattern claimed and a `Total` row. `lint` counts the files analyzed in the run (files skipped as generated or by a hook, files that failed to parse and files not reached under `--stop-after` are left out), their files with violations and their violations. `quality` counts the files of the report (after `--filter-include`, `--filter-exclude`, `--filter-metric` and `--min-risk`, before `--limit`) and their average risk, which can therefore differ from the summary's "Avg risk". The caption under each table says which files it counts.
- **Per command.** Apart from those two tables, a labeled run changes no grouping, text or markdown output; only the JSON gains keys. `counts` writes `includeLabel` beside the source-root `label` (the two are independent and may share a name) and lists it in `legend`. `complexity --limit` and `duplicate --dump-canonical` documents, which have no metadata block, get one holding only `includes` / `excludes`, and only in a labeled or `--record-patterns` run. `duplicate` labels each group member, not the group; a `mostDuplicatedFiles` row takes the label of the first member file with that path. `outline` writes `file.includeLabel`, also on the `--cross-file` index references (`byCallee`, `byConstant`, `byMember`, `byMemberUnresolved`); an `OutlineHook` sees the outline before the label is added. `doctags` records carry `includeLabel`, also when a `DocTagsHook` sees them.
- **Viewer.** The gslint Viewer shows a label as a small colored chip next to the file path (the tooltip lists the label's patterns when the report recorded them), offers a label filter (pick one or more; `(unlabeled)` is a choice too) and, for a quality report, an "Average risk per label" chart over every loaded file at the current weights. A report without labels looks as before.
- `--filter-include` and `--filter-exclude` (quality display filters) and `--exclude` take no labels: a value with `=` there is a plain glob.

## Bundled stub sets: `--bundled-stubs`

Every command that starts the Gosu runtime (all but `rules` and `init-config`) takes `--bundled-stubs <name,...>`. It makes common library types resolve when the real jar is not on the classpath, from small built-in stand-ins. v1 has two sets, kept separate so a repository on one namespace is never given the other:

| Name | Types it resolves |
|---|---|
| `javax-servlet` | the common `javax.servlet` and `javax.servlet.http` types (about 20: request, response, filter, servlet, session, cookie and their wrappers) |
| `jakarta-servlet` | the same types in `jakarta.servlet` and `jakarta.servlet.http` |

```bash
# A web-app repository linted without its container's Servlet API jar
java -jar gslint.jar lint --include src/main/gosu --src-root src/main/gosu --bundled-stubs javax-servlet

# Both namespaces, or the same from a config file (bundled-stubs=javax-servlet,jakarta-servlet)
java -jar gslint.jar lint ... --bundled-stubs javax-servlet,jakarta-servlet
```

- **Opt in only.** Nothing changes unless a set is named. A misspelled name is a usage error (exit 1) that lists the valid names.
- **A real jar always wins.** The stubs come after every jar on the classpath and only fill the classes a jar does not have. A jar that defines just `HttpServletRequest` keeps it; `HttpServletResponse` then comes from the stub.
- **Signature subsets, not the whole API.** A stub holds the types and members that lint rules and common handler code use. Valid code that calls a member a stub lacks (for example `ServletResponse.setContentType`) is reported by `--fail-on-member-error`, and `--fail-on-invalid-source` can also reject some of the resulting compile errors (a missing method call does, a read of a missing property may not); the answer there is the real jar via `--additional-jars-file`.
- **It changes what the unresolved-type gates see.** The servlet types stop being unresolved, so `--fail-on-unresolved`, `--max-unresolved` and `--max-unresolved-pct` count fewer unresolved types, and servlet-aware rules change what they report: `log-injection` can follow request parameters into log calls, and `res00g-not-in-using` stops flagging writers and streams the servlet container owns.
- **Not with `--turbo-parse`** (exit 1): turbo workers start without the user's jars, so a stub could win over a real class there.
- **`emit`** accepts the flag, but emitting bytecode against signature-only stubs is not a supported use.
- `diagnose --bundled-stubs ...` lists the sets in effect and probes the types you name with `--type`.
- When running through Maven, use `mvn process-classes exec:java -Dexec.args="..."`: the stub resources are written in the `process-classes` phase, which a plain `mvn compile` does not run.

## Type literal coercion: `--coercion`

Every command that starts the Gosu runtime takes `--coercion standard|meta-type`. It picks which implicit conversions the compiler inside gslint applies.

- **`meta-type` (default).** Standard Gosu plus one rule. Gosu allows `entity.Pet as PetHandle`, a type literal from a package named `entity` or `typekey` cast to an interface below `gw.lang.reflect.IType`, but plain Gosu does not apply the same conversion to a method argument. Without the rule, `PetLookup.find(entity.Pet)` reports "cannot be converted", or "This is an ambiguous function call" when `find` has two overloads, although the code compiles in the project's own build. The rule accepts the implicit form wherever the explicit `as` is already legal, and nothing more: a `String` parameter, or a type literal from another package, still fails.
- **Overloads.** A call that compiles keeps the overload it binds: next to a `Class<T>` overload the `Class<T>` one still wins, and next to a `String` overload the call stays an error (now "ambiguous function call"). The one exception is an `entity` type literal passed to a parameter of type exactly `gw.entity.IEntityType`: there the handle overload wins over `String` and `Class<T>`, as it does with Gosu's own `GWCoercionManager`. Rarely, when the overloads also differ in their other arguments, a call that compiles with `--coercion standard` can become ambiguous; `--coercion standard` restores it.
- **`standard`.** Plain Gosu, as gslint behaved before the rule existed; use it to compare the two or to switch the rule off.
- An unknown value is a usage error (exit 1) that lists the valid values. A coercion manager an embedder registered before start-up is always kept.
- **Not with `--turbo-parse`** when the value is `standard` (exit 1): turbo workers start Gosu in the default mode.

```bash
java -jar gslint.jar lint --include src/main/gosu --src-root src/main/gosu --coercion standard
```

## Suppressions with a date: `--suppression-config`

`@SuppressWarnings("gslint:<rule>")` on a class, function, constructor or field silences one rule there. Metadata can follow the rule name, separated by semicolons:

```gosu
@SuppressWarnings("gslint:empty-catch;until=2027-03-01;ticket=PET-123;reason=retried by the caller")
function closeQuietly(file : Closeable) { ... }

@SuppressWarnings({"gslint:empty-catch;kind=accepted-risk", "gslint:null-return"})
function findOwner(id : String) : Owner { ... }
```

| Key | Meaning |
|---|---|
| `until` | Last day the suppression is valid, as `yyyy-MM-dd` (years 2000 to 2100) |
| `reason` | Free text; put it in double quotes when it contains a semicolon |
| `kind` | `false-positive`, `accepted-risk` or `tech-debt` |
| `ticket` | Issue key or URL |

**After the `until` date the finding is reported again**, marked "(suppression expired 2027-03-01)", in JSON as `expiredSuppression`. No code has to change for that, so one commit can lint differently on different days. `lint` and `quality --lint` take `--suppression-config` to change it:

- `expired=enforce` (default): as described above. The suppression is still valid on the date itself.
- `expired=report`: the suppression keeps working, and the `expired-suppression` rule reports it. A run limited with `--rules` must list that rule too, otherwise it logs a warning.
- `expired=ignore`: the date is information only.
- `asOf=yyyy-MM-dd`: the date to use as today. The default is the machine's local date.
- `maxDate=yyyy-MM-dd`: `malformed-suppression` reports a later `until` date. There is no limit by default.

```bash
java -jar gslint.jar lint --include src/main/gosu --src-root src/main/gosu --suppression-config expired=report,asOf=2027-03-02
```

An unknown key logs a warning; a bad value for a known key stops the run.

**Sharing metadata.** Keep it in a constant and join it with `+`. Every suppression that uses the constant ends on the same day:

```gosu
class Suppressions {
  public static final var PHASE1 : String = ";until=2027-03-01;ticket=PET-123;kind=tech-debt"
}

@SuppressWarnings("gslint:empty-catch" + Suppressions.PHASE1 + ";reason=retried by the caller")
function closeQuietly(file : Closeable) { ... }
```

The constant must be `public static final var`, and is best kept in a class of its own: a constant in the annotated class can no longer be read when that class refers to a missing type. A template string (`"...${Suppressions.PHASE1}"`) does not work. When Gosu cannot evaluate the value, the whole annotation is ignored, rule name included. `malformed-suppression` reports that, except when a single value (no braces) does not compile at all, for example because the class of its constant is missing from the class path.

**Mistakes** are reported by the `malformed-suppression` rule, which is on by default, but not in a run limited with `--rules` that leaves it out. The suppression itself keeps working, so one with an invalid `until` date never expires. Neither these findings nor the returned ones change the exit code by themselves.

**When a date has passed and the source cannot change yet**, there are two ways out:

- run with `--suppression-config expired=report`; or
- put the finding in a baseline: `--write-baseline <file>`, narrowed with `--include` and `--rules` because it records every finding of the run, then `--baseline <file>`. With an existing baseline, add the new entry to it by hand. This also covers a suppression Gosu cannot evaluate.

Metadata can only be written in the annotation, not in a baseline file, and gslint reads no annotation other than `@SuppressWarnings`.

## Listing suppressed findings: `--show-suppressed`

A lint report normally only counts the findings hidden by `@SuppressWarnings("gslint:<rule>")`. With `--show-suppressed` it also lists them, apart from the reported ones, each with the suppression that hides it. Reported findings, metrics and the exit code stay the same.

```bash
# Every suppression that hides something and ends before July 2027
java -jar gslint.jar lint --include src/main/gosu --src-root src/main/gosu --show-suppressed --format json \
  | jq '.files[] | .file as $f | .sourceSuppressedViolations[]? | select(.suppressed.until != null and .suppressed.until < "2027-07-01") | {$f, rule, line, suppressed}'
```

| Format | Where |
|---|---|
| `json` | `sourceSuppressedViolations` per file: the fields of a violation plus `suppressed`, with `scope` (`class`, `function`, `constructor`, `field`, or `anonymous` for a member of an anonymous class) and whichever of `kind`, `until`, `ticket` and `reason` were given. An `until` that is no valid date is in `untilAsWritten` instead |
| `sarif` | Results with `suppressions: [{"kind": "inSource"}]`, and the `reason` as `justification` |
| `text`, `markdown` | A block after the reported findings. Markdown gives it only the room left under `maxLength` and says how many are missing. Text leaves it out with `summaryOnly` or `countsOnly` |
| `intellij` | Not listed |

- **The suppressed total changes for a suppression on a whole class.** Without the option it counts as one, because the rule does not run on that class. With it, the rule runs and every hidden finding counts.
- A class-level suppression still counts as one, with nothing listed, for a rule that collects data over the whole run (`RuleLifecycle`, `CrossFileRule`), and when the rule fails on the class, which logs a warning.
- A suppression that hides nothing is not listed. Findings hidden by a baseline or by `--invalidates` are not either; JSON has them in `invalidatedViolations`.
- `gslint:sanitizes` markers are not listed. `quality` does not have this option.

### Every suppression in the source, with `outline`

A suppression that hides nothing is missing from the list above. To take stock of what is written in the source, use `outline`: each `@SuppressWarnings` entry in `annotationDetails` has a `suppressionDetails` list with the rule (`token`), the `metadata` as written, the checked `until` date (`null` when there is none or it is not a real date from 2000 to 2100) and the `problems` in the value.

```bash
java -jar gslint.jar outline --include src/main/gosu --src-root src/main/gosu --output outline.json
jq -c '.. | objects | select(has("annotationDetails")) | (.id // .fqn // .name) as $owner | .annotationDetails[].suppressionDetails[]? | {$owner, token, until, metadata}' outline.json
```

In a SQLite database (sqlite3 3.45 or newer) the same data is in `member_suppressions` and `class_suppressions`:

```bash
java -jar gslint.jar outline --print-sqlite-loader --output load.sql
sqlite3 outline.db ".param set :src outline.json" ".read load.sql"
# Expired on 2 March 2027: the until date itself is still valid
sqlite3 outline.db "SELECT member_id AS owner, token, until, reason FROM member_suppressions WHERE until < '2027-03-02' UNION ALL SELECT fqn, token, until, reason FROM class_suppressions WHERE until < '2027-03-02'"
```

- The list says nothing about findings: whether a suppression hides one, or has expired, is for `lint` to tell.
- Not included: a property setter's annotation when the getter is written out too, annotations inside anonymous classes, values over 500 characters and values after the 50th of one annotation (the entry then has `argsTruncated`), and annotations gslint cannot evaluate reliably (`argsUnreadable`, `argsUnreliable`). A property and its field share one annotation and both list it.

## Lint Markdown reports: `--report` and `--report-focus`

When `lint` writes Markdown (`--format markdown`, `--format md`, or `--output md:<path>`), `--report <layout>` picks the document layout (ignored by other formats; an unrecognized layout exits 1 up front):

- `header-rules` (default): one-line rule cloud ordered busiest rule first, followed by `### rule` sections with per-file `**path**` groups (`--format-config compact=true` uses one-line `[path:line](url): message` bullets)
- `summary-rules`: one closed `<details>` block per rule (`<summary><code>rule</code> (N) - severity - CWE</summary>`)
- `header-summary-rules`: rule cloud above the per-rule `<details>` blocks
- `header-files`: by-file layout (rule pipe table followed by `### file` sections with `**rule**` sub-headings, or flat bullets with `fileStyle=lines`)
- `summary-files`: one closed `<details>` block per file (`<summary><b>path</b> (N) - severity - CWE</summary>`)
- `header-summary-files`: rule pipe table (or cloud) above the per-file `<details>` blocks

`--report-focus <terms>` (markdown only; comma-separated severities and/or `cwe`, e.g. `--report-focus high,cwe`) puts matching findings first (open in `summary-*` layouts) and collapses all other findings into one `Other` `<details>` block across all six layouts, with focus-first `maxLength` budgeting. If nothing matches, a one-line notice precedes the normal layout uncollapsed; if everything matches, `Other` is omitted.

Markdown `--format-config` keys: `ruleSort=count|token` (default `count` in rule layouts and `fileStyle=lines`, `token` in `fileStyle=blocks`), `ruleSummaryStyle=cloud|table` (supported in every `header-*` layout), `fileStyle=blocks|lines` (by-file layouts; replaces `compact` for by-file layouts), `cwe=off|text|link`, `cweTooltip=title|description|none`, `cwePills=true|false`, `summaryCount=violations|distinct|none`, `showSeverity=true|false`, `showIncludeLabel=true|false`, `pathSegments=N` (default `5`; `0` for full path), `ruleDescriptions=off|header|body` (`summary-rules` and `header-summary-rules`), `ruleCloudLinks=true|false` (GitHub-only anchor links in `header-rules` and `header-summary-rules`), and `reportFocus` (populated by `--report-focus`; on the CLI use `--report-focus` for comma-separated lists because `--format-config` splits on commas).

## Analysis & Reporting

### `quality`
Produces a per-file risk score (0-N) by combining complexity, coupling (fan-in/fan-out), file size, doc coverage, and test coverage into one number. Where `lint` tells you what's specifically wrong on a line, `quality` tells you which files are the most expensive to maintain and change - every file gets a score even with zero lint violations. Supports `--auto-risk` (percentile-based weight calibration), `--rule-risk` (fold lint violations into the score), and rich filtering. With either inheritance flag on, the text (default and inheritance-groups), JSON and markdown (except `test-roi`) reports say how many types it skipped (`summary.inheritance` in JSON). `--fan-in-inheritance` credits a type's callers to its implementors, but only callers that make a dispatching call through it (a constant reader is not one) and not for ancestors that carry no behavior; `--fan-in-inheritance-exclude <glob,...>` skips chosen ancestors. `--include-inherited` adds the methods and complexity of Gosu supertypes in the scan set (a base that is not analyzed in the run, such as a library class or a file `--include`, `--exclude` or `--sample` leaves out, contributes nothing) and `--include-inherited-exclude <glob,...>` leaves out chosen bases, such as a shared base class every type extends. Like `coverage`, its test-coverage-related factors rely on the same test-file naming convention (or `--test-class-pattern`) to identify test files - a mismatch here skews the risk score, not just a coverage number. A `--jacoco-report` that is missing or not a JaCoCo report stops the run (exit 1) before anything is written, and every file the run writes (`--output`, baselines, `--generate-type-order`, `--prewarm-cache-file`, `--shape-cache-file`) is checked against the sources, the files it reads and its other outputs, so a mistyped path cannot overwrite them.

`quality` also reads `rule.<rule>.<key>` entries, `skip-rules` and the generated-code keys from its `--config` files, the way `lint` does (see "Config files" above), so one `common.properties` can tune the lint pass of both commands. A file's `skip-rules` only narrows the lint pass when one runs; it never switches it on, so sharing a file with `lint` does not change the score of a run without a lint pass. With one, a generated file gets no `--rule-risk` points, because no rule runs on it. A `--rule-risk` rule runs even when a file or `--skip-rules` names it, and the report no longer lists such a rule as skipped.

The lint pass skips generated files as `lint` does (`@Generated`, `--skip-path-patterns`, `--generated-markers`), says how many it skipped, and lints them with `--include-generated`. Their metrics, coupling and duplicate detection always stay in the report. `--rule-severity` and `--rule-weight` work as in `lint` and do not change the risk score. A finding a rule reports for the whole run, for example on a `.properties` file, is listed under `runFindings` in the JSON report and in SARIF, and is never scored. Two differences from `lint` remain: `quality` does not analyze `.gst` and `.gsp` files, and the other lint-only flags such as `--try-harder` and `--mad-model` are not available.

`quality --lint --lint-hook <class>` runs a `LintHook` in that lint pass, as `lint --lint-hook` does. It can register rules (which `--rules` and `--rule-risk` may then name), skip files, and drop or rewrite findings before they are scored. A file the hook skips keeps its metrics; if the hook aborts, the report is written without lint findings and the exit code is 1. A `lint-hook` key in a config file shared with `lint` works like the typed flag, so `quality` then needs `--lint` (or another flag that starts the lint pass).

`quality --outline outline.json` also writes the document that `outline --cross-file --output outline.json` writes, from the same parse, so one run gives the scores, the lint findings and the outline:

```bash
java -jar $JAR quality --include src/ --src-root src/ --lint \
    --format none --output json:quality.json --outline outline.json
```

The outline uses the defaults of the `outline` options that `quality` does not have, such as `--skip-trivial-members` and `--max-callee-refs`, even when a shared config file sets them. It covers every analyzed file, whatever `--limit`, `--min-risk` and the display filters show. Templates and programs (`.gst`, `.gsp`) are not in it. `--fan-in-inheritance` and `--reflect-util-coverage` also add their callers and references to it. Two files that define one type stop the run, as in `outline`, and `--sample` cannot be combined with it. A file that cannot be outlined is listed in `metadata.outlineRun` and logged, and does not change the exit code; an outline that cannot be written makes the run fail. It is written before the lint pass, so it exists even when a gate then fails the run. `--outline-hook <class>` runs an `OutlineHook` as `outline --outline-hook` does. Typed without `--outline` it is an error; an `outline-hook` key in a config file shared with `outline` is then ignored.

`quality --format dot` and `--format ascii` draw the type dependency graph instead of the per-file table, which is the quickest way to see *why* a file is risky: what it depends on, what depends on it, and which classes sit in a dependency cycle (cycle members are red, the `--limit` highest-risk files are bold). Use `dot` for a picture of the whole code base or one area, and `ascii` for a small text diagram you can paste into a PR description or commit message. `--limit`, `--min-risk` and `--format-config` shape the graph, and `--output dot:deps.dot` or `--output ascii:deps.txt` writes one alongside another format.

```bash
# Whole-project picture: render the graph with Graphviz
java -jar $JAR quality --include src/ --src-root src/ --format dot --limit 30 | dot -Tsvg -o deps.svg

# One class and its neighbors as text, ready to paste into a PR
java -jar $JAR quality --include src/ --src-root src/ --format ascii --format-config focus=OrderService,maxNeighbors=5
```

`--format-config` keys: `cluster` (group by package), `colorByInstability`, `cycleClusters` (dashed box around each cycle), `sizeByFanout` and `edgeLabels` apply to `dot`; `focus` (class-name globs), `maxNeighbors` and `hints` apply to both. Only types in the analyzed sources appear; external libraries are left out. `coverage --format dot` is the coverage-colored variant of the same graph.

Without a JaCoCo report, test coverage is an estimate: a method counts as tested when a test calls it by name, and methods it calls get partial, indirect credit. A call written in a test does not prove the method ran (a branch not taken, an exception thrown first, a mock). With `--jacoco-report jacoco.xml`, the report decides for every class it lists: a method that ran counts as tested (and as directly tested when its own test also calls it by name), and a method that did not run is untested with no indirect credit, whatever the tests call. Classes the report does not list keep the estimate. JaCoCo also lists classes no test touched, so a report from only some of your test suites would mark everything the other suites test as untested: for such a report use `--jacoco-mode additive`, which only adds the methods that ran to the estimate and never takes credit away. Even with a report the ratio is a guide, not an exact measure: it counts a method as tested if any of it ran, whether or not a test checked the result, and "directly tested" still depends on a test calling the method by name.

### `coverage`
Produces a per-file testability/coverage report from static analysis - a narrower, coverage-focused sibling of `quality`. By default it identifies test files by naming convention (simple name ending in `Test`/`Tests`); use `--test-class-pattern` if your codebase names tests differently.

### `complexity`
Reports cyclomatic and cognitive complexity per function. See [COMPLEXITY.md](COMPLEXITY.md) for the full metric reference.

### `constants`
Reports static-final constant usages with flow-control classification (e.g., is a constant used in a branch condition, a return value, a log message).

### `counts`
Reports raw counts about a code base as flat per-file JSON records, so two teams that run it with the same configuration get the same numbers under the same field names. Counts state facts and measure no risk: no thresholds, scores or ranking. Three tiers: lexical (physical, blank, comment-only, code-only and mixed lines, TODO/FIXME/HACK comment lines, two approximate fields; works on any folder, no parsing); structural (a run with `--src-root` parses every class file: types by kind, methods, constructors, property accessors, statements, and the longest method, most parameters, deepest nesting, most methods in one type and max cyclomatic and cognitive complexity, each with the member id and line that hold it, plus `hasCompilerErrors` and `unresolvedTypeCount`); and test counts (`testClassCount` by name, `testCaseCount` by annotation or supertype chain). `--lexical-only` skips the parse. Give the project's jars with `--additional-jars` so types resolve; an unresolved type never rejects a file, it shows in `unresolvedTypeCount`. `--per-method` adds a `methods` array per file; `--test-class-pattern`, `--test-base-pattern` and `--test-annotation-pattern` replace the test conventions. Field definitions are in the legend of the JSON report.

```
java -jar gslint.jar counts --include src/main/gosu --include src/test/gosu --src-root main=src/main/gosu --src-root test=src/test/gosu --output json:counts.json --format none
```

`--src-root` is optional here and accepts `label=path`: the label groups the output (`unassigned` when no root is given). Labels work in the `src-root` config key and in `--set src-root=label=path`, not in the legacy comma-separated `init-src-roots` key (an entry there that contains `=` is dropped as a missing folder). A label may contain spaces but not a comma or a leading `@` (the command line splits on commas and expands `@file` before gslint sees the value); it may not be empty, `unassigned`, `Total` or contain control characters. With a source root, `--include` must name files or directories at or below a root (a parent folder of the roots finds nothing). With no source root, a directory that has a child folder named `src` or `test` is read through those children only (the file resolver's convention, the same as for every command), and a filename-only glob such as `*.gs` matches nothing. Every variant of a line count is its own field, so `jq` builds any roll-up: `jq '[.files[] | select(.label=="main") | .physicalLines] | add' counts.json`. A field that does not apply to a file (a `.gst` template has only `physicalLines` and `blankLines`) is left out of its record, never written as `0` or `null`; a file that cannot be read has `readError: true` and no counts. `--format none` with `--output json:path` writes only the file; `--format-config pretty=false` gives compact JSON; `--fail-if-empty` exits 1 after writing the report when no file matched. `--format md` writes a markdown summary for a pull-request comment or job summary. It opens with a heading in short form (`705 files, 71k lines`), a line with the code, comment and blank share of all lines, and a note that the figures are measurements and not a verdict on the code. The tables are lines, structure, tests and approximate counts, then ratios (the three shares, methods per type, test cases per test class, commented-out code lines per 1,000 lines), file length (mean, median, p75, p90, p95, p99 and maximum, by nearest rank over the files that report a length) and where the largest values are (the file, and for the method measures the member id, behind each maximum; a tie lists the files that share it, up to five, then "and N more"). `--report by-topic` (default) has labels as rows and a totals row when there is more than one label; `--report scorecard` has measures as rows and labels as columns. Cells hold the full value with thousands separators, and a cell is `n/a` when no file of its row has the field. `--format-config` keys for markdown: `showFooter=false` drops the Definitions and jq blocks, `showJqExamples=false` only the jq block, `sectionMarkers=true` wraps each section in `<!-- BEGIN:id -->` and `<!-- END:id -->` comments, `linkFiles=true` turns a number that comes from exactly one file (the longest file, the longest method, max cyclomatic and cognitive complexity, the longest value in the file length table, a one-file count, and each file of a tie) into a link to that file, the method ones anchored at the method's start line (needs `--scm-base-url` and `--scm-commit-hash`, each a value or `auto` to read `.git`, plus `--scm-strip-prefix` when run from outside the repository root), `linkStyle` (`absolute` or `root-relative`) and `scmProvider` (`auto`, `github`, `bitbucket-cloud` or `bitbucket-server`). The jq example at the end of the report uses the report's first label. `--sample` is refused (a count of a sample is not a count). Two runs on the same tree are byte-identical once `jq 'del(.metadata)'` removes the time stamp.

## Structure & Tooling Integration

### `outline`
Exports a structural JSON skeleton of each file - classes, members, line ranges, hashes, complexity - without full source. Always emits JSON (no `--format` flag).

```
java -jar gslint.jar outline --include src/ --src-root src/ --output outline.json
```

To get the quality report from the same run, use `quality --outline outline.json` (see `quality` above).

Output is one `outlines` entry per file (trimmed here; real entries also carry hashes, complexity and call indexes). Each member has a stable `id` you can use to track it across runs:

```json
{
  "metadata": { "tool": "gslint", "command": "outline", "filesInspected": 1 },
  "outlines": [{
    "file":  { "path": "Pricing.gs", "lineCount": 20, "language": "gosu" },
    "class": {
      "fqn": "Pricing", "kind": "class", "startLine": 1, "endLine": 20,
      "functions": [{
        "id": "Pricing#total(java.util.List<java.lang.Integer>)",
        "signature": "function total(items : java.util.List<java.lang.Integer>) : int",
        "returnType": "int", "startLine": 2
      }]
    }
  }]
}
```

### `doctags`
Extracts structured tags such as `@issue` or `@requirements` from doc comments. Any tag name is extracted (gslint gives none a meaning); `--tag` only filters. Output is JSON by default; `--format csv|text|md` and `--output format:path` write other formats, and a `DocTagsHook` can enrich or reshape the records.

```
java -jar gslint.jar doctags --include src/test --src-root src/main --src-root src/test --tag issue,requirements --only-tagged --format csv
```

`--split-values requirement` adds a `values` array that splits a tag on whitespace, `,` and `;`; add `--value-pattern '[A-Z]+-\d+'` to take the regex matches instead, so `@requirement ABC-123: see ABC-456` gives `["ABC-123", "ABC-456"]`.

Select test classes with `--include` on the test source root; there is no test filter. Each record lists the annotation names written on it (`annotations`, for example `Test`), so tests and tagged helpers can be told apart downstream. An empty result exits 0; add `--fail-if-empty` in CI to exit 1 when no tag was found (a mistyped `--tag`, a wrong `--include`), and `--skip-generated` to leave out files marked `@Generated` or `DO NOT EDIT`. A file with a definite compiler error exits 1 with its file, line and message on stderr.

### `duplicate`
A two-phase, cross-file, whole-corpus clone detector - answers "where is this function body copy-pasted elsewhere in the codebase," not "is this specific construct a code smell" (that's what `lint`'s duplication-pattern rules, e.g. `duplicate-branch-code`, are for). Supports three detection algorithms (`hash`/`winnow`/`vector`).

```
java -jar gslint.jar duplicate --include src/ --src-root src/ [--algorithm winnow]
```

The default `hash` algorithm reports functions with the same structure (names and constants are ignored; operators, `true`/`false`, which variable is used where, and block structure are compared). Here `totalCopy` is a copy-paste of `total`:

```
  Duplicate Group 1  [2 functions, same structure (names and constants ignored)]
  ----------------------------------------------------------------
  src/Pricing.gs          tokens   17 | line    2
    total(List<Integer>)

  src/Pricing.gs          tokens   17 | line   11
    totalCopy(List<Integer>)

  Lines of code scanned    :     28
  Total functions analyzed :      3
  Duplicate groups found   :      1
  Redundant lines (approx) :      8
```

Use `--algorithm winnow` to also catch near-duplicates (copy-paste with edits).

Bad option values (`--min-instances` below 2, `--min-tokens`, `--kgram-size` or `--winnow-window` below 1, `--similarity` outside 0.0 to 1.0, an unknown or empty `--algorithm` entry, an invalid `--skip-group-path-regex`) exit 1 with a one-line message before any file is parsed, and `quality --duplicate` applies the same checks to its `--dup-*` twins. An `--output` path that is (or links to) a source file is refused instead of overwritten. With a chain such as `vector,hash`, each stage narrows the next and only the last stage's groups are reported. The report lists files that were skipped (no class, unreadable) and counts functions left out by `--skip-fluent`, `--skip-functions`, constructors and missing bodies. Library callers use `DuplicateService` (see `kb/duplicate_command.md`).

`vector` groups each function with the first seed it is close to instead of merging chains of matches into one large group, and defaults to `--similarity 0.95` and `--vector-var-cap 5` (`winnow` keeps 0.85 and `hash` ignores the value; give `--similarity` to set every stage). `--max-size-ratio` (default 3, 0 = off) stops `winnow` and `vector` from matching functions of very different size. `--max-pairwise-members` (default 20) bounds the pairwise detail in JSON and SARIF so a very large group cannot exhaust memory; `quality` has the `--dup-max-size-ratio`, `--dup-max-pairwise-members` and `--dup-vector-var-cap` twins.

`quality --duplicate --format json` runs the same detection inside the quality pass and writes the same `summary`, `extremes` and `groups` sections under its `duplication` key, so one reader handles both reports (`--slim-json` leaves out the feature vectors and pairwise detail). Each group has a `groupId`, its index in `groups`, which the per-file `duplicateGroups` entries of the quality report point at. The summary's `settings` object records the algorithm, similarity thresholds and minimums the run used, defaults included.

#### Narrowing a noisy report

If the first run finds too many groups, give the run its types before changing any threshold: pass the class path and, for packages the parser cannot see, `--additional-default-packages "com.example.*"` (the `.*` form is required). A type that cannot be resolved changes which functions are indexed, so counts from two settings would otherwise mix two effects. Then change one flag at a time and read a few groups after each change.

1. `--min-tokens` (default 10) is the main size filter. Ten tokens is roughly a one-line getter, 40 a short method, 80 or more a whole routine. Raising it drops the small wrappers first and leaves fewer, larger groups.
2. `--min-instances` (default 2) sets how many copies a group needs. Three means "this is repeated", five means "this is a pattern". `--min-copies` hides small groups from the report without changing what is detected.
3. `--skip-group-path-regex` removes noise you already understand, such as demo data, generated code or intentional per-version copies. A group is dropped when any member's path matches, so a group that mixes matching and non-matching files disappears whole.

With `winnow` or `vector`, the fourth knob is `--similarity`: raise it for fewer, closer matches. `--scope within-file` keeps only duplication inside one file, which also removes copies spread across versioned folders. `vector` is a coarse match (a similar mix of statements and calls), so use it to survey templated code and read a group before acting on it.

### `astdump`
Parses a single file and dumps its raw Gosu AST tree - a debugging aid for understanding how the parser represents a given construct before writing a rule against it. Takes the file via `--file` (not positional), needs `--src-root` like the other commands, and can filter to one function via `--function`. `--format` is `text` (default), `json` or `dot` (Graphviz). Add `--resolve` to also see what the parser bound each call, `new` and field access to (the overload, its declaring owner, argument types), `--annotate-complexity cyclomatic|cognitive` to show complexity increments on each node, and `--max-depth` to cap the tree depth. The dump is the parse tree, not what Gosu does at run time. JSON output gives each node's character `offset` and `length`; text output shows line numbers only.

```
java -jar gslint.jar astdump --file Greeter.gs --src-root . --function greet
```

Each source line is printed once, with the AST nodes that start on it indented underneath. Node labels are the parser's interface names (`IIfStatement`, `IReturnStatement`), so they are the names to use when writing a rule. A declaration's `ModifierListClause` node is labeled with its effective modifiers (`private static`, `abstract`, `override`); a plain public declaration stays unlabeled, so `--hide-boilerplate` still hides it.

```
AST Dump: Greeter.gs
2 | function greet(name : String) : String {
  |  IFunctionStatement  function greet(java.lang.String) -> java.lang.String
  |  └─ ParameterListClause
  |     └─ ParameterDeclaration  name : java.lang.String
  |  └─ IStatementList
3 | if (name == null) {
  |     └─ IIfStatement
  |        └─ EqualityExpression  ==
  |           └─ IIdentifierExpression  name
  |           └─ NullExpression
4 | return "Hello, stranger"
  |        └─ IReturnStatement
  |           └─ StringLiteral  "Hello, stranger"
6 | return "Hello, " + name
  |     └─ IReturnStatement
  |        └─ AdditiveExpression  +
  |           └─ StringLiteral  "Hello, "
  |           └─ IIdentifierExpression  name
```

(Trimmed here: the real output also lists `ModifierListClause`, `NameInDeclaration` and `TypeLiteral` nodes.)

### `emit`
Compiles Gosu source files and writes `.class` files to disk (including inner/block/lambda classes), reusing the same `--include`/`--src-root`/`--additional-jars-file` setup as `lint`/`quality` - a one-step way to get `.class` files without invoking `gosuc` yourself, as long as that setup is correct.

## Diagnostics & Setup

### `diagnose`
Verifies the Gosu runtime environment without running a full scan: reports which `--additional-jars` loaded successfully vs. are missing, probes specific type names for resolution (pass via repeated `--type`), and lists which lint rules improve in accuracy once those types resolve. Useful for debugging `ErrorType`/type-incomplete results before a real run.

```
java -jar gslint.jar diagnose --src-root src/ --type java.util.List --type com.example.Missing
```

```
Gosu runtime: initialized

Type resolution probes (1/2 resolved):
  java.util.List       [OK]  (JRE)
  com.example.Missing  [!!]  unresolved

Rules that require resolved types (significant degradation without):
  annotated-base, anonymous-class, command-injection, raw-type, sql-injection, ...
Rules that improve with resolved types (fallback exists):
  bigdecimal-constant, catch-throwable, float-equality, ...
```

An `[!!]` probe means that type is an `ErrorType` in a real run - add the JAR that provides it with `--additional-jars-file`.

### `init-config`
Dumps every rule's default configuration to a `.properties` template - a starting point for customizing thresholds/severities without hand-writing the file from scratch.

### `rules`
Lists all available lint rules and their tokens - the same data that generates [RULES.md](RULES.md), but queryable from the CLI.
