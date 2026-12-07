# Other Commands

`gslint` ships as a single JAR with several sub-commands, dispatched by `Main`. `lint` (see [README.md](README.md)) is the default and primary command. This page briefly covers the others.

Each command has its own set of arguments, distinct from `lint`'s. Run `java -jar gslint.jar <command> --help` to see the full flag list for any command.

All commands accept `--include`/`--init-src-root` the same way `lint` does, unless noted otherwise. Within each section, commands are ordered from most to least commonly reached for.

## Config files

Every command that takes `--include` (`lint`, `quality`, `outline`, `duplicate`, `complexity`, `constants`, `coverage`, `doctags`, `emit`) also takes `--config <file>...`, and the flag can be repeated. A config file is a plain `.properties` file whose keys are that command's flag names without the dashes: `min-tokens=60` means `--min-tokens 60`. Keep the files in the repository (for example under `gslint/`) and run from the repository root: relative paths in values mean "from the working directory", exactly as typed on the command line. Use forward slashes in paths (`C:/proj/src`): a `.properties` file reads a backslash as an escape, so `C:\proj\src` loses its separators (a warning says so).

```properties
# gslint/common.properties - shared by every command
init-src-root=src/main/gosu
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

This runs as if you had typed `--init-src-root src/main/gosu --include src/main/gosu --exclude ... --algorithm winnow ...`. With `--log-level CONFIG`, one line per key says what it became.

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
- `lint` keeps its older keys: `rule.<rule>.<key>=value`, `skip-rules`, `skip-path-patterns`, `init-src-roots`, `generated-markers`, `generated-marker-scan-lines`. They keep their meaning (they add to the command line's values and are never turned into flags). On the other commands `init-src-roots` becomes `--init-src-root` entries, relative to the file's folder.
- A flag of another command in a shared file is skipped quietly. Keep only keys that mean the same thing for every command in a shared file: `limit`, `format`, `output` and `show-snippet` exist in several commands with different meanings, so they belong in the per-command files.
- A key with a dot that is not `rule.*` (for example `acme.team`) belongs to a wrapper and is skipped. An unknown key gets a warning with a suggestion (`mintokens` - did you mean `min-tokens`?) and the run continues.
- `config`, `set` and `help` inside a file are ignored with a warning.
- A value cannot start with `@` (it would be read as an argument file) or be `--`.

**Argument files (`@args.txt`)** work exactly as before. For now, use either an argument file or `--config`, not both. A run with an argument file cannot use `--set` or a config file that sets flags (the command line cannot be read until the argument file is expanded, so the files' settings cannot be layered correctly); it is refused with a message that says to move the argument file's contents into a config file. The one exception is a config file that adds no flag: on `lint`, a config file that holds only `rule.*` and the legacy lint keys adds no flag, so it still works next to an argument file; on `quality` the same holds for `rule.*` and `skip-rules`. The Windows wildcard recipe (`--rules manifold*`) is easier in a config file (`rules=manifold*`), which never passes through `java.exe`.

**Safety.** No command writes over one of its own config files: `--output`, `--write-baseline`, the output directories of `outline` and `emit`, and `--shape-cache-file` are checked against every `--config` file, and the run stops before writing.

**Reports** show the command line as typed (`--config [file]`); the files' contents are not copied into a report.

The commands that take no source roots (`rules`, `init-config`) and the single-file tools (`astdump`, `diagnose`) have no `--config`.

**Embedding gslint.** Code that runs gslint from its own `main` or build has three routes, depending on how it builds its arguments:
- It parses a command line with its own JCommander: call `ConfigFileExpander.expand(command, argsPrototype, argv)`, parse `getArgs()`, and, when its command line held an `@file` token, call `ConfigFileExpander.checkArgumentFileRun` after the parse, as `Main` does. The result also carries the notes and warnings (nothing is logged for you) and the keys no gslint flag used.
- It fills an arguments object itself: `ConfigFiles.newArgs(DuplicateArgs::new, sources)` returns a fresh object with the sources applied, so the wrapper's own assignments afterwards win (a list it appends to keeps the files' entries, a list it replaces does not). A source is a file or a `Properties` object the wrapper holds, for example defaults bundled in its own jar (`ConfigSource.of(name, props)`, put first so a team's file overrides it). Keys with a dot that are not `rule.*` (`acme.team=payments`) come back as unclaimed keys, so the wrapper reads its own settings from the same file.
- It fills `LintArgs` by hand and adds sources to `configSources`: `LintService` and `QualityService` apply the `rule.*` entries and `skip-rules` (for custom rules too); flag keys such as `min-tokens` are applied only by the first two routes.

## Bundled stub sets: `--bundled-stubs`

Every command that starts the Gosu runtime (all but `rules` and `init-config`) takes `--bundled-stubs <name,...>`. It makes common library types resolve when the real jar is not on the classpath, from small built-in stand-ins. v1 has two sets, kept separate so a repository on one namespace is never given the other:

| Name | Types it resolves |
|---|---|
| `javax-servlet` | the common `javax.servlet` and `javax.servlet.http` types (about 20: request, response, filter, servlet, session, cookie and their wrappers) |
| `jakarta-servlet` | the same types in `jakarta.servlet` and `jakarta.servlet.http` |

```bash
# A web-app repository linted without its container's Servlet API jar
java -jar gslint.jar lint --include src/main/gosu --init-src-root src/main/gosu --bundled-stubs javax-servlet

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

## Analysis & Reporting

### `quality`
Produces a per-file risk score (0-N) by combining complexity, coupling (fan-in/fan-out), file size, doc coverage, and test coverage into one number. Where `lint` tells you what's specifically wrong on a line, `quality` tells you which files are the most expensive to maintain and change - every file gets a score even with zero lint violations. Supports `--auto-risk` (percentile-based weight calibration), `--rule-risk` (fold lint violations into the score), and rich filtering. With either inheritance flag on, the text (default and inheritance-groups), JSON and markdown (except `test-roi`) reports say how many types it skipped (`summary.inheritance` in JSON). `--fan-in-inheritance` credits a type's callers to its implementors, but only callers that make a dispatching call through it (a constant reader is not one) and not for ancestors that carry no behavior; `--fan-in-inheritance-exclude <glob,...>` skips chosen ancestors. `--include-inherited` adds the methods and complexity of Gosu supertypes in the scan set (a base that is not analyzed in the run, such as a library class or a file `--include`, `--exclude` or `--sample` leaves out, contributes nothing) and `--include-inherited-exclude <glob,...>` leaves out chosen bases, such as a shared base class every type extends. Like `coverage`, its test-coverage-related factors rely on the same test-file naming convention (or `--test-class-pattern`) to identify test files - a mismatch here skews the risk score, not just a coverage number. A `--jacoco-report` that is missing or not a JaCoCo report stops the run (exit 1) before anything is written, and every file the run writes (`--output`, baselines, `--generate-type-order`, `--prewarm-cache-file`, `--shape-cache-file`) is checked against the sources, the files it reads and its other outputs, so a mistyped path cannot overwrite them.

`quality` also reads `rule.<rule>.<key>` entries and `skip-rules` from its `--config` files, the way `lint` does (see "Config files" above), so one `common.properties` can tune the lint pass of both commands. A file's `skip-rules` only narrows the lint pass when one runs; it never switches it on, so sharing a file with `lint` does not change a quality score. A `--rule-risk` rule runs even when a file or `--skip-rules` names it, and the report no longer lists such a rule as skipped.

`quality --format dot` and `--format ascii` draw the type dependency graph instead of the per-file table, which is the quickest way to see *why* a file is risky: what it depends on, what depends on it, and which classes sit in a dependency cycle (cycle members are red, the `--limit` highest-risk files are bold). Use `dot` for a picture of the whole code base or one area, and `ascii` for a small text diagram you can paste into a PR description or commit message. `--limit`, `--min-risk` and `--format-config` shape the graph, and `--output dot:deps.dot` or `--output ascii:deps.txt` writes one alongside another format.

```bash
# Whole-project picture: render the graph with Graphviz
java -jar $JAR quality --include src/ --init-src-root src/ --format dot --limit 30 | dot -Tsvg -o deps.svg

# One class and its neighbors as text, ready to paste into a PR
java -jar $JAR quality --include src/ --init-src-root src/ --format ascii --format-config focus=OrderService,maxNeighbors=5
```

`--format-config` keys: `cluster` (group by package), `colorByInstability`, `cycleClusters` (dashed box around each cycle), `sizeByFanout` and `edgeLabels` apply to `dot`; `focus` (class-name globs), `maxNeighbors` and `hints` apply to both. Only types in the analyzed sources appear; external libraries are left out. `coverage --format dot` is the coverage-colored variant of the same graph.

### `coverage`
Produces a per-file testability/coverage report from static analysis - a narrower, coverage-focused sibling of `quality`. By default it identifies test files by naming convention (simple name ending in `Test`/`Tests`); use `--test-class-pattern` if your codebase names tests differently.

### `complexity`
Reports cyclomatic and cognitive complexity per function. See [COMPLEXITY.md](COMPLEXITY.md) for the full metric reference.

### `constants`
Reports static-final constant usages with flow-control classification (e.g., is a constant used in a branch condition, a return value, a log message).

### `counts`
Reports raw counts about a code base as flat per-file JSON records, so two teams that run it with the same configuration get the same numbers under the same field names. Counts state facts and measure no risk: no thresholds, scores or ranking. Three tiers: lexical (physical, blank, comment-only, code-only and mixed lines, TODO/FIXME/HACK comment lines, two approximate fields; works on any folder, no parsing); structural (a run with `--init-src-root` parses every class file: types by kind, methods, constructors, property accessors, statements, and the longest method, most parameters, deepest nesting, most methods in one type and max cyclomatic and cognitive complexity, each with the member id and line that hold it, plus `hasCompilerErrors` and `unresolvedTypeCount`); and test counts (`testClassCount` by name, `testCaseCount` by annotation or supertype chain). `--lexical-only` skips the parse. Give the project's jars with `--additional-jars` so types resolve; an unresolved type never rejects a file, it shows in `unresolvedTypeCount`. `--per-method` adds a `methods` array per file; `--test-class-pattern`, `--test-base-pattern` and `--test-annotation-pattern` replace the test conventions. Field definitions are in the legend of the JSON report.

```
java -jar gslint.jar counts --include src/main/gosu --include src/test/gosu --init-src-root main=src/main/gosu --init-src-root test=src/test/gosu --output json:counts.json --format none
```

`--init-src-root` is optional here and accepts `label=path`: the label groups the output (`unassigned` when no root is given). Labels work in the `init-src-root` config key and in `--set init-src-root=label=path`, not in the legacy comma-separated `init-src-roots` key (an entry there that contains `=` is dropped as a missing folder). A label may contain spaces but not a comma or a leading `@` (the command line splits on commas and expands `@file` before gslint sees the value); it may not be empty, `unassigned`, `Total` or contain control characters. With a source root, `--include` must name files or directories at or below a root (a parent folder of the roots finds nothing). With no source root, a directory that has a child folder named `src` or `test` is read through those children only (the file resolver's convention, the same as for every command), and a filename-only glob such as `*.gs` matches nothing. Every variant of a line count is its own field, so `jq` builds any roll-up: `jq '[.files[] | select(.label=="main") | .physicalLines] | add' counts.json`. A field that does not apply to a file (a `.gst` template has only `physicalLines` and `blankLines`) is left out of its record, never written as `0` or `null`; a file that cannot be read has `readError: true` and no counts. `--format none` with `--output json:path` writes only the file; `--format-config pretty=false` gives compact JSON; `--fail-if-empty` exits 1 after writing the report when no file matched. `--format md` writes a markdown summary for a pull-request comment or job summary. It opens with a heading in short form (`705 files, 71k lines`), a line with the code, comment and blank share of all lines, and a note that the figures are measurements and not a verdict on the code. The tables are lines, structure, tests and approximate counts, then ratios (the three shares, methods per type, test cases per test class, commented-out code lines per 1,000 lines), file length (mean, median, p75, p90, p95, p99 and maximum, by nearest rank over the files that report a length) and where the largest values are (the file, and for the method measures the member id, behind each maximum; a tie lists the files that share it, up to five, then "and N more"). `--report by-topic` (default) has labels as rows and a totals row when there is more than one label; `--report scorecard` has measures as rows and labels as columns. Cells hold the full value with thousands separators, and a cell is `n/a` when no file of its row has the field. `--format-config` keys for markdown: `showFooter=false` drops the Definitions and jq blocks, `showJqExamples=false` only the jq block, `sectionMarkers=true` wraps each section in `<!-- BEGIN:id -->` and `<!-- END:id -->` comments, `linkFiles=true` turns a number that comes from exactly one file (the longest file, the longest method, max cyclomatic and cognitive complexity, the longest value in the file length table, a one-file count, and each file of a tie) into a link to that file, the method ones anchored at the method's start line (needs `--scm-base-url` and `--scm-commit-hash`, each a value or `auto` to read `.git`, plus `--scm-strip-prefix` when run from outside the repository root), `linkStyle` (`absolute` or `root-relative`) and `scmProvider` (`auto`, `github`, `bitbucket-cloud` or `bitbucket-server`). The jq example at the end of the report uses the report's first label. `--sample` is refused (a count of a sample is not a count). Two runs on the same tree are byte-identical once `jq 'del(.metadata)'` removes the time stamp.

## Structure & Tooling Integration

### `outline`
Exports a structural JSON skeleton of each file - classes, members, line ranges, hashes, complexity - without full source. Always emits JSON (no `--format` flag).

```
java -jar gslint.jar outline --include src/ --init-src-root src/ --output outline.json
```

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
java -jar gslint.jar doctags --include src/test --init-src-root src/main --init-src-root src/test --tag issue,requirements --only-tagged --format csv
```

`--split-values requirement` adds a `values` array that splits a tag on whitespace, `,` and `;`; add `--value-pattern '[A-Z]+-\d+'` to take the regex matches instead, so `@requirement ABC-123: see ABC-456` gives `["ABC-123", "ABC-456"]`.

Select test classes with `--include` on the test source root; there is no test filter. Each record lists the annotation names written on it (`annotations`, for example `Test`), so tests and tagged helpers can be told apart downstream. An empty result exits 0; add `--fail-if-empty` in CI to exit 1 when no tag was found (a mistyped `--tag`, a wrong `--include`), and `--skip-generated` to leave out files marked `@Generated` or `DO NOT EDIT`. A file with a definite compiler error exits 1 with its file, line and message on stderr.

### `duplicate`
A two-phase, cross-file, whole-corpus clone detector - answers "where is this function body copy-pasted elsewhere in the codebase," not "is this specific construct a code smell" (that's what `lint`'s duplication-pattern rules, e.g. `duplicate-branch-code`, are for). Supports three detection algorithms (`hash`/`winnow`/`vector`).

```
java -jar gslint.jar duplicate --include src/ --init-src-root src/ [--algorithm winnow]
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

#### Narrowing a noisy report

If the first run finds too many groups, give the run its types before changing any threshold: pass the class path and, for packages the parser cannot see, `--additional-default-packages "com.example.*"` (the `.*` form is required). A type that cannot be resolved changes which functions are indexed, so counts from two settings would otherwise mix two effects. Then change one flag at a time and read a few groups after each change.

1. `--min-tokens` (default 10) is the main size filter. Ten tokens is roughly a one-line getter, 40 a short method, 80 or more a whole routine. Raising it drops the small wrappers first and leaves fewer, larger groups.
2. `--min-instances` (default 2) sets how many copies a group needs. Three means "this is repeated", five means "this is a pattern". `--min-copies` hides small groups from the report without changing what is detected.
3. `--skip-group-path-regex` removes noise you already understand, such as demo data, generated code or intentional per-version copies. A group is dropped when any member's path matches, so a group that mixes matching and non-matching files disappears whole.

With `winnow` or `vector`, the fourth knob is `--similarity`: raise it for fewer, closer matches. `--scope within-file` keeps only duplication inside one file, which also removes copies spread across versioned folders. `vector` is a coarse match (a similar mix of statements and calls), so use it to survey templated code and read a group before acting on it.

### `astdump`
Parses a single file and dumps its raw Gosu AST tree - a debugging aid for understanding how the parser represents a given construct before writing a rule against it. Takes the file via `--file` (not positional), needs `--init-src-root` like the other commands, and can filter to one function via `--function`. `--format` is `text` (default), `json` or `dot` (Graphviz). Add `--resolve` to also see what the parser bound each call, `new` and field access to (the overload, its declaring owner, argument types), `--annotate-complexity cyclomatic|cognitive` to show complexity increments on each node, and `--max-depth` to cap the tree depth. The dump is the parse tree, not what Gosu does at run time. JSON output gives each node's character `offset` and `length`; text output shows line numbers only.

```
java -jar gslint.jar astdump --file Greeter.gs --init-src-root . --function greet
```

Each source line is printed once, with the AST nodes that start on it indented underneath. Node labels are the parser's interface names (`IIfStatement`, `IReturnStatement`), so they are the names to use when writing a rule.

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
Compiles Gosu source files and writes `.class` files to disk (including inner/block/lambda classes), reusing the same `--include`/`--init-src-root`/`--additional-jars-file` setup as `lint`/`quality` - a one-step way to get `.class` files without invoking `gosuc` yourself, as long as that setup is correct.

## Diagnostics & Setup

### `diagnose`
Verifies the Gosu runtime environment without running a full scan: reports which `--additional-jars` loaded successfully vs. are missing, probes specific type names for resolution (pass via repeated `--type`), and lists which lint rules improve in accuracy once those types resolve. Useful for debugging `ErrorType`/type-incomplete results before a real run.

```
java -jar gslint.jar diagnose --init-src-root src/ --type java.util.List --type com.example.Missing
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
