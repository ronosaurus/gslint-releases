# gslint - Gosu Linter

Static analyzer for the open-source [Gosu](https://gosu-lang.github.io/) programming language. It parses `.gs`, `.gsx`, `.gst`, and `.gsp` source files using the Gosu compiler's own AST API (`gw.lang.parser.*`) and reports violations in Text, JSON, SARIF, Markdown, and IntelliJ-clickable console output.

- **Single self-contained JAR:** Only depends on Gosu itself (bundled in the uber JAR, or bring your own Gosu with the thin library JAR) - no servers, databases, or third-party tools to install; drop it into any CI pipeline and run with `java -jar`
- **Tested Gosu versions:** 1.14.x, 1.15.x, 1.17.x, 1.18.5 (O), **1.18.7 (P)**, 1.18.11 (Q), 1.18.18
- Targets Java 11 bytecode for `gosu-core` parity; usable on JDK 11, 17, 21; peeked at upcoming 1.20.0-SNAPSHOT (JDK 25)
- Gosu has been a stable language for over a decade; there should be flexibility with running the **1.18.7** build against newer or older versions of the language

## Rule Philosophy

> This project ships a curated set of language-level rules. It serves as a foundational component for larger code quality efforts and will not reach feature parity with general-purpose linters. If you're building a Gosu framework or application platform, write custom rules targeting your domain APIs.

## Other Commands

`lint` is the default and primary command, and the focus of this README. The same JAR also ships risk scoring (`quality`), clone detection (`duplicate`), and several other analysis and diagnostic commands. See [COMMANDS.md](COMMANDS.md) for the full list.

A companion viewer app lets you load a `lint --format json` report to explore and filter violations (group by file or rule, filter by severity/rule token), a `quality --format json` report to interactively re-weight risk factors, or a `duplicate --format json` report to browse clone groups by group, file or package - no build step, no server. A `quality --lint --duplicate --format json` report fills all three tabs (Risk, Violations, Duplicates). The easiest way to use it is to download the standalone, single-file `gslint-<version>-viewer.html` from a release and open it in your browser. If you have cloned the repo, you can instead open `viewer/index.html` locally.

## How It Works

The linter depends directly on `gosu-core`: `GosuClassParser.parseFull()` produces an `IParsedElement` AST that rules walk.
The focus is on the public `gw.lang.*` interface hierarchy, with occasional dips into `gw.internal.gosu.*`.

```mermaid
flowchart LR
    SRC["<b>Gosu Sources</b><br/>.gs, .gsx, .gst, .gsp"] --> AST
    JARS["<b>Dependency JARs & Stubs</b><br/>for full type resolution"] -.->|optional| AST

    subgraph JAR["gslint.jar (single JAR)"]
        AST("<b>GosuClassParser</b><br/>Compiler AST & type resolution") --> ENG("<b>Rules & Tools</b><br/>195+ built-in & custom SPI")
    end

    ENG -->|Text / Markdown| PR["Terminal & PR Comments"]
    ENG -->|SARIF| SARIF["GitHub Code Scanning &<br/>SARIF Viewers"]
    ENG -->|JSON| VIEW["CI Gates &<br/>gslint Viewer"]

    classDef accent fill:#0d6efd1a,stroke:#0d6efd,stroke-width:1.5px
    classDef muted fill:#6c757d14,stroke:#6c757d,stroke-width:1px
    class AST,ENG accent
    class SRC,JARS,PR,SARIF,VIEW muted
```

## ErrorType and Type Resolution

When the Gosu compiler cannot resolve a referenced type because its JAR is not on the classpath, it substitutes `gw.lang.reflect.IErrorType`.
Rules that inspect types will see `ErrorType` instead of the real type, which means type-dependent rules (e.g., `raw-type`, `res00g-*`) may silently miss violations or produce lower-confidence results.

If results look incomplete, see [Troubleshooting and Noise Control](#troubleshooting-and-noise-control).

### Specifying source roots: `--src-root`

Specify the source root directory where Gosu files are located. This is required for the Gosu runtime to properly resolve types and package structures:

```bash
java -jar gslint.jar --src-root src
```

```bash
java -jar gslint.jar --include "src/**/*.gs" --src-root src
```

For multiple source roots (e.g., separate source and test directories), specify `--src-root` multiple times:

```bash
java -jar gslint.jar --includes "src/**/*.gs","test/**/*.gs" --src-root src --src-root test
```

### Include Pattern and Source Root Alignment

`--include` and `--src-root` serve different purposes and must be aligned:

- **`--include`** - which files to analyze (glob patterns, file paths, directories)
- **`--src-root`** - where Gosu should look for type information and package structure

**Files matched by your include pattern should live under the `--src-root` directories you specify.** If they don't, the Gosu runtime cannot resolve types correctly, and rules depending on type information will produce `ErrorType` results and lower-confidence findings.

**Correct usage:**
```bash
# Scan files under src/; src-root points to src/
java -jar gslint.jar --include "src/**/*.gs" --src-root src

# Scan both src/ and test/; each with its own root
java -jar gslint.jar --include "src/**/*.gs" --include "test/**/*.gs" \
  --src-root src --src-root test
```

**Incorrect usage (misaligned):**
```bash
# ❌ Scans everything, but src-root only points to src/
# Files outside src/ won't resolve types correctly
java -jar gslint.jar --include "**/*.gs" --src-root src
```

When include patterns and roots are misaligned, type resolution will be incomplete, and you'll see `[!] type-incomplete` warnings in the output.

### Providing dependency JARs: `--additional-jars-file` (strongly recommended)

Pass a plain-text file that lists JAR paths, relative or absolute. Put one per line, or separate them with `;` (`:` also works on Linux and macOS). Lines starting with `#` or `//` are comments.

A heredoc is an easy way to write the file, comments included, in a pipeline step:

```bash
cat <<'EOF' > dependencies.txt
# JSON
libs/jackson-databind-0.0.0.jar
libs/jackson-core-0.0.0.jar
// annotations
libs/jackson-annotations-0.0.0.jar
EOF
java -jar gslint.jar --include src --src-root src --additional-jars-file dependencies.txt
```

> **Local Maven repositories:** It's not recommended to generate the file by including all JAR files from a local Maven repository. Local repositories may track multiple versions of the same JAR. You should determine the runtime dependencies for your project and only include those JARs.

**No Servlet API jar in the repository?** Web-app code usually gets it from the container at run time. `--bundled-stubs javax-servlet` (or `jakarta-servlet`, or both) makes the common Servlet API types resolve from built-in stubs instead of reporting them as unresolved; a real jar listed in `--additional-jars-file` always wins. Details: [COMMANDS.md](COMMANDS.md#bundled-stub-sets---bundled-stubs).

The linter reports a resolution confidence summary at the end of each run:

```
-- Resolution Confidence --
  Fully Resolved:     42 violations ( 88%)
  Type-Incomplete:     6 violations ( 13%)

Tip: Violations marked [!] type-incomplete were detected despite unresolved types.
...
```

Individual violations are flagged with `[!] type-incomplete` in text output and `"fullyResolved": false` in JSON.

**Recommendation:** Treat type-incomplete violations as lower-confidence findings.

## Rule Reference

See [RULES.md](RULES.md) for a comprehensive reference of all 195+ linting rules. For complexity metrics (cyclomatic and cognitive complexity), see [COMPLEXITY.md](COMPLEXITY.md).

## Command-Line Usage

```bash
# Common case: analyze a source directory recursively
java -jar gslint.jar --include src --src-root src

# Common case: pass a glob directly (quote to prevent shell expansion)
java -jar gslint.jar --include "src/**/*.gs" --src-root src

# Single file
java -jar gslint.jar --include src/foo/Bar.gs --src-root src

# Mixed: multiple include patterns and a single file
java -jar gslint.jar --include "src/main/**/*.gs" --include "src/integration/**/*.gs" --include src/Util.gs --src-root src
```

### Path separators in include patterns (Windows)

Use **forward slashes** (`/`) in all patterns. They work identically on Windows, Linux, and macOS, making patterns portable across CI environments without modification.

```bash
# Recommended - portable everywhere
java -jar gslint.jar --include "src/**/*.gs" --src-root src

# Also accepted on Windows, but not portable to Unix CI and not religiously tested
java -jar gslint.jar --include "src\**\*.gs" --src-root src
```

### Wildcards in option values (Windows)

On Windows, `java.exe` itself expands any argument containing `*` into the names of matching files in the current folder before gslint starts, and quoting does not prevent it. So `--rules "manifold*"` or `--enable-rules "redundant-*"` silently breaks when a file with a matching name sits in the folder you run from, and a bare `*` always does. (On Linux and macOS only the shell expands, so quoting the pattern is enough.) To pass a wildcard through untouched, put the options in an argument file, one token per line, and run `java -jar gslint.jar @args.txt`:

```text
--include
src
--src-root
src
--enable-rules
*
```

For now, use either an argument file or `--config`, not both: a run that has an `@argfile` and a `--config` file that sets flags is refused. A config file is the alternative to the argument file for wildcards too (`enable-rules=*` in the file never passes through `java.exe`); see [COMMANDS.md](COMMANDS.md#config-files).

### Running without the uber JAR

When you want to avoid the uber JAR - for example, when embedding the linter in a larger build that already has gosu-core on the classpath - use `-cp` to assemble the classpath yourself:

```bash
# With your own dependency JARs on the classpath for full type resolution
java -cp "gslint.jar:gosu-core-1.18.7.jar:gosu-core-api-1.18.7.jar:<other jars>:lib/myapp.jar" org.gslint.Main --include src --src-root src

# Windows (semicolon separators)
java -cp "gslint.jar;gosu-core-1.18.7.jar;gosu-core-api-1.18.7.jar;<other jars>;lib/myapp.jar" org.gslint.Main --include src --src-root src
```

### Embedding gslint in your own tool

A Java program can call gslint without starting a process. Call the `*Service` classes, such as `LintService`: `execute` prints and writes what the command does, `analyze` (lint, counts, doctags, etc.) only returns the data and ignores output options. Both return a result with `exitStatus()`, and neither ends the JVM. An `outline` returns 0 even when every file failed, so also check `getOutcome()` on its result.

**One set of source roots per JVM.** Gosu starts once, on the first call. A later call in the same JVM that passes other `--init-src-root` folders or `--additional-jars` does not fail or warn: it silently keeps the first ones, so its types can show as unresolved. Use a new JVM for a different code base.

To add your own flags to a command, extend its arguments class and hand the extension to `org.gslint.Main.run`. gslint keeps the parsing, `--config` files, `--help` and error messages:

```java
import gw.internal.ext.com.beust.jcommander.Parameter;   // the copy inside Gosu, which gslint uses
import org.gslint.CommandExtension;
import org.gslint.cli.LintArgs;
import org.gslint.cmd.LintResult;
import org.gslint.cmd.LintService;
// JDK imports omitted

public final class PetLint {

    public static final class PetLintArgs extends LintArgs {
        @Parameter(names = "--ci", description = "Use our CI settings.")
        public boolean ci;

        @Parameter(names = "--team-report", description = "Lint, and also write a summary to this file.")
        public File teamReport;
    }

    public static void main(String[] argv) {
        int status = org.gslint.Main.run(argv,
            CommandExtension.of("lint", PetLintArgs.class, PetLintArgs::new, PetLint::lint));
        if (status != 0) {
            System.exit(status);
        }
    }

    static OptionalInt lint(PetLintArgs args) {
        if (args.ci) {                                // pre-step: adjust the arguments, lint still runs
            args.failOnParseError = true;
            args.format = "sarif";
        }
        if (args.teamReport != null) {                // wraps lint: same output, plus a summary
            LintResult result = LintService.execute(args);
            if (result.report() != null) {            // null when the user only asked for help
                PetReports.write(args.teamReport,     // your own helper (not shown)
                        "findings: " + result.report().totalViolations());
            }
            return OptionalInt.of(result.exitStatus());
        }
        return OptionalInt.empty();                   // no --team-report: gslint runs lint itself
    }
}
```

`report()` is null when the user only asked for `--rule-config help` or `--format-config help`. A tool that calls a service directly can print a failure as gslint does with `CommandErrors.describe(e)`. More on config files, hooks and the exceptions: [COMMANDS.md](COMMANDS.md#config-files).

### Rule selection

```bash
# Run only specific rules
java -jar gslint.jar --include src --rules empty-catch,dead-assignment --src-root src

# Run all rules except the listed ones
java -jar gslint.jar --include src --skip-rules complex-boolean --src-root src

# Mix built-in and custom rules
java -jar gslint.jar --include src --rules "empty-catch,com.example.MyRule,dead-assignment" --src-root src
```

A custom rule class extends `BaseRule`, carries `@RuleToken` with a token no other rule uses, and has a no-arg constructor (it need not be public).

### Output formats

```bash
# Default text output
java -jar gslint.jar --include src --src-root src

# JSON - suitable for CI result parsing
java -jar gslint.jar --include src --format json --src-root src

# SARIF - for GitHub Code Scanning, VS Code, and other SARIF consumers
java -jar gslint.jar --include src --format sarif --src-root src

# Markdown - a PR-summary comment for GitHub or Bitbucket
java -jar gslint.jar --include src --format markdown --src-root src > out.md
```

To add your own content to the SARIF output (rule help, `security-severity`, a few lines of code around each finding, a run `automationDetails.id`), write a `SarifCustomizer` subclass and name it with `--sarif-customizer com.example.MyCustomizer`. The flag works for `lint`, `quality --lint` (with `--output sarif:path`), `complexity` and `duplicate`, and can be repeated. A team that already ships a `--lint-hook` class can return the customizer from `LintHook.sarifCustomizer()` instead. A customizer that throws fails the run.

The linter's output goes to `stdout`, so pipe it into a file (`... > report.txt`) or into another processor such as `jq` when you need structured filtering or CI artifact capture.

### Using gslint in a pipeline

A good place for gslint is after compile and before unit tests: compile → lint → unit tests. The compiler rejects broken code first, the dependency JARs are already available for `--additional-jars-file`, and lint findings arrive without waiting for the tests.

Exit code `0` means the analysis completed, and **findings alone never fail the run**. Exit code `1` means gslint could not do its job: invalid arguments, an error, or an opt-in gate you enabled (`--fail-on-parse-error`, `--fail-on-invalid-source`, `--fail-on-unresolved`, `--max-unresolved`, `--max-unresolved-pct`, `--fail-on-member-error`) tripped, or a custom hook aborted the run (the JSON then carries `"aborted": true` and an `abortReason`). Source the compiler rejects does not fail the run unless you enable a gate for it.

So check the exit code first, so a broken analysis is never mistaken for a clean one, and only then apply your own policy to the JSON. For example, to abort the pipeline when any violation is reported, or when a rule crashed or a file failed to parse:

```bash
java -jar gslint.jar --include src --src-root src --format json > report.json || exit 1   # analysis failure
jq -e '([.files[].violations[]] | length) == 0 and (.parseErrors | length) == 0 and (.ruleErrors | length) == 0' report.json > /dev/null \
  || { echo "gslint reported findings or errors"; exit 1; }
```

`jq -e` exits nonzero when its result is `false`, which is what stops the pipeline.

A shorter version that only cares about violations:

```bash
jq -e '[.files[].violations[]] | length == 0' report.json > /dev/null || exit 1
```

More selective policies, using the same `report.json`:

```bash
# Fail only on selected rules or on a severity (set severities with --rule-config, see below)
jq -e '[.files[].violations[] | select(.rule == "empty-catch" or .severity == "critical")] | length == 0' report.json > /dev/null || exit 1

# Allow a violation budget: fail only when there are more than 25 violations
jq -e '[.files[].violations[]] | length <= 25' report.json > /dev/null || exit 1

# Inspect unresolved types (most-referenced first); the key is absent when everything resolved
jq '.lintSummary.unresolvedTypes // {}' report.json
```

### Progress tracking

For long-running analyses, many sub-commands support `--show-progress` to track analysis in real time. Progress is printed to `stderr` every ~10% of files and a final summary.

```bash
# Enable progress output (useful for CI and interactive runs)
java -jar gslint.jar --include src --show-progress --src-root src

# Combine with JSON output - progress goes to stderr, JSON to stdout
java -jar gslint.jar --include src --format json --show-progress --src-root src > report.json
```

Progress output is sent to `stderr` so it does not interfere with structured output (`--format json` or `--format sarif`) piped to `stdout`.

### Rule configuration via command line

```bash
# Single rule
java -jar gslint.jar --include src --rule-config too-many-args:maxArgs=4 --src-root src

# Multiple rules: semicolons separate rules, commas separate key=value pairs
java -jar gslint.jar --include src --src-root src \
  --rule-config "empty-catch:allowCommentedCatch=true;too-many-args:maxArgs=4;too-many-returns:maxReturns=4"

# Multiple --rule-config flags (equivalent to the semicolon form)
java -jar gslint.jar --include src --src-root src \
  --rule-config complex-boolean:maxOperators=2 \
  --rule-config empty-catch:allowCommentedCatch=true
  
# Single rule with --skip-rules (other rules still run)
java -jar gslint.jar --include src --skip-rules "complex*" --src-root src
```

### Rule configuration via properties file

```bash
cat <<'EOF' > lint.properties
# this is a comment
rule.empty-catch.allowCommentedCatch=true
rule.too-many-args.maxArgs=4
rule.too-many-returns.maxReturns=4
rule.complex-boolean.maxOperators=2
rule.excessive-newlines.maxBlankLines=2
rule.too-many-throws.maxThrows=2
EOF
java -jar gslint.jar --include src --src-root src --config lint.properties
```

`--config` can be repeated (`--config common.properties lint.properties`; a later file wins), and a file can also hold any flag of the command as `flag-name=value` (`include=src`, `format=json`, `exclude=**/generated/**`). A flag typed on the command line replaces the files' value for that flag. `rule.*`, `skip-rules`, `skip-path-patterns`, `init-src-roots`, `generated-markers` and `generated-marker-scan-lines` keep the meaning described here and stay additive with the command line. All other commands that take `--include` read config files the same way; see [COMMANDS.md](COMMANDS.md#config-files) for the layering rules, `--set` and `key+=value`.

### Custom severity

Each rule violation can carry a custom severity label. Severity values are free-form strings - define whatever scheme fits your project (e.g., `critical/high/low`, `blocking/warning/info`, `P0/P1/P2`).

**Priority:** CLI `--rule-config` overrides properties file; properties file overrides the `@RuleToken` annotation default on a custom rule.

**Via command line:**

```bash
# Mark a single rule's violations as "critical"
java -jar gslint.jar --src-root src --rule-config complex-boolean:severity=critical

# Multiple rules with different severities (combine with other config keys freely)
java -jar gslint.jar --src-root src \
  --rule-config "empty-catch:severity=blocking;dead-assignment:severity=warning;print-statement:severity=info"

# Severity and a threshold in the same rule-config entry
java -jar gslint.jar --src-root src \
  --rule-config "complex-boolean:maxOperators=2,severity=critical"
```

**Via properties file:**

```properties
# lint.properties

# Per-rule severity overrides
rule.empty-catch.severity=blocking
rule.dead-assignment.severity=warning
rule.print-statement.severity=info

# Skip rules - comma-separated tokens; globs are supported
# Merged with --skip-rules before rule resolution.
# Ignored when --rules is active on the CLI (explicit include-list takes precedence).
skip-rules=print-statement,manifold*
```

```bash
java -jar gslint.jar --include src --src-root src --config lint.properties
```

Severity is surfaced in the output:

- **Text:** `[severity: critical]` appended to the violation line
- **JSON:** `"severity": "critical"` field on each violation object
- **SARIF:** the severity sets the `level` field (`critical` and `high` give `error`, `medium` gives `warning`, `low` and `info` give `note`; `error`, `warning`, `note` and `none` pass through; any other value gets the default), and the original value is kept in the result's `properties.severity`

**Via `@RuleToken` (for custom rules):** Set a compile-time default severity in the annotation. It applies to every violation from that rule and can be overridden at runtime via `--rule-config` or a properties file.

```java
@RuleToken(value = "my-rule", displayName = "My Rule", severity = "high")
public class MyRule extends BaseRule<MyRule.Violation> { ... }
```

### Common flags

| Flag | Description | Default |
|------|-------------|---------|
| `--include <path>...` | Files, directories or globs to analyze (required; repeatable) | - |
| `--src-root <path>` | Source root for Gosu runtime/type resolution (alias: `--init-src-root`). Required to properly resolve types and package structures. Can be specified multiple times for multiple roots. | - |
| `--additional-jars-file <file>` | JAR paths for type resolution (one per line or semicolon-separated) | - |
| `--rules <list>` | Comma-separated rule tokens (or fully-qualified class names) to run. Supports glob patterns: `manifold*`, `*expansion*` | All rules |
| `--skip-rules <list>` | Comma-separated rule tokens to exclude. Supports glob patterns: `manifold*`, `*expansion*` | - |
| `--enable-rules <list>` | Comma-separated rule tokens (globs allowed) to switch on even if disabled by default; combine with `--skip-rules` (a rule in both stays skipped) | - |
| `--config <file>...` | Properties file(s) with rule configuration (`rule.<rule>.<key>=value`) and any flag of the command as `flag-name=value`; repeatable, a later file wins, a flag typed on the command line wins over the files (see [COMMANDS.md](COMMANDS.md#config-files)) | - |
| `--rule-config <str>` | Inline rule configuration (`rule:key=value;rule2:key=value`) | - |
| `--format <fmt>` | Output format: `text`, `json`, `sarif`, `intellij` (alias `idea`), `markdown` (alias `md`) | `text` |
| `--output <format:path>...` | Also write a report to a file (`text`, `json`, `sarif`, `markdown`); repeatable | - |
| `--write-baseline <file>` | Record every finding from this run in a baseline file | - |
| `--baseline <file>` | Suppress findings already recorded in the baseline file | - |
| `--lint-hook <class>...` | `LintHook` subclass to run during analysis (repeatable) | - |
| `--fail-on-parse-error`, `--fail-on-invalid-source`, `--fail-on-unresolved`, `--fail-on-member-error` | Exit `1` on the named problem (see [Using gslint in a pipeline](#using-gslint-in-a-pipeline)) | off |
| `--max-unresolved <n>`, `--max-unresolved-pct <p>` | Exit `1` when unresolved types exceed the limit | off |

Run `java -jar gslint.jar lint --help` for every flag.

## Troubleshooting and Noise Control

**Findings say `type-incomplete`, or type-dependent rules seem silent.** Gosu could not resolve some types, usually because a dependency JAR is missing. Run [`diagnose`](COMMANDS.md#diagnose) with the types you care about; an `[!!]` line means that type is unresolved in a real run. Then supply the JARs that provide it with [`--additional-jars-file`](#providing-dependency-jars---additional-jars-file-strongly-recommended) and rerun.

```bash
java -jar gslint.jar diagnose --src-root src --type com.example.Missing
```

**Generated code is producing findings.** Classes annotated `@Generated` are skipped by default. For generators that do not add that annotation, skip by path or by a header marker:

```bash
# Skip by path. Globs match the path relative to the source root, and "**/" needs at least one
# directory above the match, so use "generated/**" for a top-level folder and "**/generated/**" for nested ones.
java -jar gslint.jar --include src --src-root src --skip-path-patterns "generated/**,**/generated/**"

# Skip files whose first lines (default 25) contain any marker, case-insensitive
java -jar gslint.jar --include src --src-root src --generated-markers "DO NOT EDIT,auto-generated"
```

`--include-generated` turns all of this filtering off.

**Adopting gslint on an existing codebase.** A baseline records today's findings so a run reports only new ones:

```bash
java -jar gslint.jar --include src --src-root src --write-baseline baseline.json   # record
java -jar gslint.jar --include src --src-root src --baseline baseline.json         # report only new findings
java -jar gslint.jar --include src --src-root src --prune-baseline baseline.json   # drop entries that no longer occur
```

Check `baseline.json` into version control. `--baseline-name` adds a label (for example `release-3.1`) to the file. `--baseline`, `--write-baseline` and `--prune-baseline` are mutually exclusive.

## Extending with Custom Rules

If you work on a platform built using Gosu and need additional rules you can write those rules yourself and load them alongside the built-in ones.

Add `gslint.jar` to your compile classpath, extend `BaseRule<V extends Violation>`, annotate the class with `@RuleToken`, and package your rules into a separate JAR.

For a complete worked example (Java source, build, packaging, and the command that loads it), see [CUSTOM-RULES.md](CUSTOM-RULES.md).

The runner distinguishes built-in tokens from custom class names by the presence of a `.` - anything containing a `.` is treated as a fully-qualified class name and loaded via reflection.

```bash
# Custom rule only (skip all built-ins explicitly)
java -jar gslint.jar --src-root src \
  --rules com.example.rules.MyRule \
  --rules-only-custom

# Mix built-in tokens and custom class names freely
java -jar gslint.jar --src-root src \
  --rules "empty-catch,com.example.rules.MyRule,dead-assignment"

# --skip-rules works the same way
java -jar gslint.jar --src-root src \
  --skip-rules com.example.rules.MyRule

# Custom rule with configuration
java -jar gslint.jar --src-root src \
  --rules com.example.rules.MyRule \
  --rules-only-custom \
  --rule-config "com.example.rules.MyRule:threshold=5"
```

A class named in `--rules` can be configured by that class name or by its `@RuleToken` name. If both set the same key, the `@RuleToken` value is used and a warning is logged, even when the class-name value is on the command line and the other is in a file. A rule registered by a hook is configured by its `@RuleToken` name only.

Your JAR must be on the classpath at runtime. Use `-cp` or merge it with the uber JAR at build time:

```bash
# Unix: colon-separated classpath
java -cp "gslint.jar:my-rules.jar" org.gslint.Main \
  --src-root src --rules com.example.rules.MyRule

# Windows: semicolon-separated classpath
java -cp "gslint.jar;my-rules.jar" org.gslint.Main \
  --src-root src --rules com.example.rules.MyRule

# With explicit gosu JARs (no uber JAR)
java -cp "gslint.jar:gosu-core-1.18.7.jar:gosu-core-api-1.18.7.jar:<other jars>:my-rules.jar" \
  org.gslint.Main \
  --src-root src --rules com.example.rules.MyRule
```

_Gosu is a trademark of Guidewire Software, Inc. gslint is not affiliated with or endorsed by Guidewire._