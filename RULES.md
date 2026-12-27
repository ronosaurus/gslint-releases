# Rules Reference

> **Rule philosophy:** This project ships a curated set of language-level rules that work across any Gosu codebase. It serves as a foundational component for larger code quality efforts and will not reach feature parity with general-purpose linters. If you're building a Gosu framework or application platform, write custom rules targeting your domain APIs.

200+ rules across several categories, listed alphabetically. Each section shows the CLI rule token, what it detects (including any configurable options), and FAIL/PASS examples drawn from the test fixtures.

<!-- BEGIN:rules -->
### dataflow

| Token | Detects |
|-------|---------|
| `closed-resource-return` | Flags a function that returns the resource declared by its own using block, so the caller receives it already closed. |
| `ctor-delegation-param` | Flags constructor parameters not forwarded in explicit 'this(...)' delegation calls. |
| `dead-assignment` | Flags a local assigned a non-trivial value that is overwritten before it is read. |
| `dead-null-check` | Flags a null check on a variable that is already provably non-null - just constructed, or already guarded by an earlier early-return check. |
| `identity-return` | Flags functions that perform work but return their input parameter unchanged. |
| `null-return` | Flags functions with a collection, map or array return type that return 'null'; return an empty one instead. |
| `self-assignment` | Flags an assignment of a variable, field or property to itself, such as x = x or this.x = this.x. |
| `setter-ignores-value` | Flags a property setter that never reads its value parameter. |
| `unused-ctor-params` | Flags constructor parameters that are never read. |
| `unused-local` | Flags a local variable that is declared and never mentioned again. *(disabled by default - activate with `--enable-rules unused-local`)* |
| `unused-loop-index` | Flags a for-each 'index' or 'iterator' variable that the loop body never reads. |
| `unused-private-member` | Flags private fields and functions that are never referenced within their top-level class. |
| `unused-private-parameter` | Flags a parameter of a private function that is never read. *(disabled by default - activate with `--enable-rules unused-private-parameter`)* |
| `wrong-null-guard-operator` | Flags a null guard with an inverted operator, or one that comes after the access it should protect. |

<details>
<summary>closed-resource-return examples</summary>

Flags a `return` of the variable that the enclosing `using` block declares, also in
parentheses or behind a cast such as `r as Reader`. The block closes the resource on the way
out, so the caller receives it already closed.

```gosu
// Noncompliant: the reader is closed before the caller can read from it
function open(path : String) : FileReader {
  using (var r = new FileReader(path)) {
    return r
  }
}

// Compliant: return a value read from the resource, not the resource itself
function firstChar(path : String) : int {
  using (var r = new FileReader(path)) {
    return r.read()
  }
}
```

Not flagged: values derived from the resource (`r.read()`), wrappers over it
(`new Foo(r)`), the `using (existing)` form, lambdas that return it later, locks and
other non-closeable resources, unresolved types, and types whose `close()` does nothing
(`ByteArrayOutputStream`, `ByteArrayInputStream`, `StringWriter`,
`CharArrayWriter`) when declared as exactly that type.

</details>
<details>
<summary>ctor-delegation-param examples</summary>

Detects constructors that delegate to another overload via `this(...)`
without forwarding all of their parameters.

**Purpose:** Catch copy-paste errors where a constructor accepts a parameter
but hardcodes a value in the delegation call instead of forwarding the parameter:

```gosu
// BUG: askForConfirmation param is ignored; 'false' is hardcoded
construct(askForConfirmation : boolean) {
  this(Location.DEFAULT, false)   // should be: this(Location.DEFAULT, askForConfirmation)
}

construct(target : Location, askForConfirmation : boolean) {
  // real implementation
}
```

**Scope:** This rule checks that parameters either appear in the delegation
arguments OR are referenced elsewhere in the constructor body (e.g., assigned to
fields, logged, transformed). A parameter used in the body is not a forgotten
forwarding - it is intentionally consumed by the delegating constructor.

Example that WILL be flagged (parameter not in delegation AND not used in body):
```gosu
construct(foo : Foo) {
  this(Widget.DEFAULT)  // foo received but never used - likely a copy-paste bug
}
```

Example that will NOT be flagged (parameter not in delegation, but IS used in body):
```gosu
construct(foo : Foo) {
  this()               // delegates to no-arg overload for base init
  _foo = foo           // parameter consumed here - intentional
}
```

**Note:** This rule only checks `this(...)` delegation calls,
not `super(...)`, since parent constructors may have different signatures.

A constructor with compile errors is skipped.

</details>
<details>
<summary>dead-assignment examples</summary>

Flags local variables that are assigned a non-trivial value which is then
overwritten before being read - the first assignment was wasted.

### Flagged - non-trivial value assigned and immediately overwritten
```gosu
function example() {
  var result = computeResult()    // VIOLATION: overwritten before use
  result = computeOtherResult()
  return result
}
```

### Not flagged - trivial initializer (null, 0, false, "")
```gosu
function example() {
  var result : String = null      // OK: trivial sentinel initializer
  result = computeResult()
  return result
}
```

### Not flagged - variable is read before reassignment
```gosu
function example() {
  var x = computeResult()
  print(x)                        // read here - clears pending
  x = computeOtherResult()        // no dead assignment
}
```

### Not flagged - compound assignment reads the variable
```gosu
function example() {
  var x = computeResult()
  x = x + "_suffix"               // x is read on the RHS - not dead
}
```

Only straight-line code is checked. An assignment inside an `if`, loop, `try` or
`switch` is not flagged.

</details>
<details>
<summary>dead-null-check examples</summary>

Flags a `!= null` check on a local variable or parameter that is provably redundant
because the variable was either just constructed with `new`, or was already guarded by an
earlier `== null` check whose branch unconditionally returns or throws. Only an `if`
whose entire condition is the `!= null` check is examined.

### Flagged - checking a freshly-constructed value
```gosu
function example() {
  var x = new Foo()
  if (x != null) {     // VIOLATION: x was just constructed, cannot be null
    x.doWork()
  }
}
```

### Flagged - checking after an early-return guard already proved non-null
```gosu
function example(item : Item) {
  if (item == null) {
    return
  }
  if (item != null) {   // VIOLATION: already known non-null after the guard above
    item.doWork()
  }
}
```

### Not flagged - reassignment between the guard and the check
```gosu
function example(item : Item) {
  if (item == null) {
    return
  }
  item = maybeReplace(item)   // reassignment - item's nullness is unknown again
  if (item != null) {         // OK - not redundant
    item.doWork()
  }
}
```

A reassignment inside a nested statement, such as a branch, a loop, a `try`, a
`switch` or a `using` block, also makes the earlier fact unknown, whether or not
it runs.

### Not flagged - break/continue does not prove non-null for the rest of the function
```gosu
function example(items : List<Item>) {
  for (item in items) {
    if (item == null) {
      continue   // only skips this iteration - does not make 'item' non-null afterward
    }
    if (item != null) {   // OK - not flagged; break/continue guards are out of scope
      item.doWork()
    }
  }
}
```

Fields are never tracked (any method call may reassign them), and neither is a local that
some lambda or anonymous class in the function assigns to (calling it may null the variable).

</details>
<details>
<summary>identity-return examples</summary>

Detects functions that accept a parameter, perform other work, and then return
that same parameter unchanged. This is likely a logic error where the computed
result was forgotten, e.g.:

```gosu
// BUG: does work but returns original param
function processNames(names : List<String>) : List<String> {
  var result = names.map(\n -> n.toUpperCase())  // work done
  return names   // VIOLATION: should be 'return result'
}
```

By default a return of a parameter is flagged only when the function also has a local of the
return type derived from that parameter, as above. Pure pass-through functions, functions with
another return of a different value, and parameters that are reassigned or mutated are not flagged.

Config: `requireTransformVar` (default `true`; `false` flags any such return,
pass-throughs included), `treatVoidCallsAsWrites` (default `true`),
`treatReceiverCallsAsWrites` (default `false`) and `mutatingMethodPatterns`
(comma-separated globs of method names that count as writes).

</details>
<details>
<summary>null-return examples</summary>

Detects functions whose declared return type is a collection (any `Iterable`, such as
`List` or `Set`), a `Map` or an array, and that contain a literal
`return null` (optionally cast). `return x ? null : y` is not detected.

Returning `null` from a collection-typed function is a common source of
`NullPointerException` at call sites that iterate the result without a null check.
The preferred alternatives are returning an empty collection or an empty array.

### Flagged - collection, map or array return type and body contains `return null`
```gosu
function getItems() : List<String> {
  if (someCondition) {
    return null           // VIOLATION
  }
  return new ArrayList<String>()
}

function getValues() : String[] {
  if (someCondition) {
    return null           // VIOLATION
  }
  return new String[0]
}
```

### Not flagged - empty collection returned instead
```gosu
function getItems() : List<String> {
  if (someCondition) {
    return Collections.emptyList()    // OK
  }
  return items
}
```

### Not flagged - return type is not a collection or array
```gosu
function findFirst() : String {
  return null    // not checked - return type is not a collection/array
}
```

A null return inside a lambda or anonymous class belongs to that callable, not
the enclosing collection function. This rule does not check a lambda's own return type.

</details>
<details>
<summary>self-assignment examples</summary>

Flags an assignment of a variable, field or property to itself.

`x = x` changes nothing. It is almost always a typo, and the common version is a
constructor or setter whose parameter has the same name as the field: the author meant to copy
the parameter into the field but wrote the parameter on both sides, so the field is never set.
The same applies when a field is assigned from the property that reads it
(`_label = Label` for `var _label : String as Label`), and to a chain such as
`this._name = this._name`.

Compound assignments such as `x += 1` change the value and are not flagged, and
neither is a right side that calls something (`_name = _name.trim()`), because a call can
return a different value.

Mirrors the Gosu compiler warning `MSG_SILLY_ASSIGNMENT`, which is normally only
visible in an IDE. The rule adds the member-chain forms (`this.x = this.x`,
`other.x = other.x`) that the compiler does not check. Those forms are flagged only for
plain fields; assigning a real property to itself (`bean.Name = bean.Name`) runs the
setter, which is sometimes done on purpose, so it is left alone. A chain is only compared when
every step is a plain field: a call or a property getter in the chain (`nodes.get(0).val = nodes.get(1).val`) can give a different object each time, so the statement is not reported, even
when both sides are written identically (a known limit).

```gosu
// Noncompliant
construct(name : String) {
  name = name                  // the field is never set
}
function reset() {
  this._name = this._name      // no effect
}

// Compliant
construct(name : String) {
  _name = name
}
```

</details>
<details>
<summary>setter-ignores-value examples</summary>

Flags a property setter that never reads the value it is given, so whatever the caller
assigned is silently thrown away.

```gosu
// Noncompliant: 'n' is never used, the assignment is discarded
property set Name(n : String) {
  _name = "fixed"
}

// Noncompliant: assigns the field to itself
property set Name(n : String) {
  _name = _name
}

// Compliant
property set Name(n : String) {
  _name = n
}
```

To stay safe when types do not resolve, any mention of the parameter's name in the body (a
read, a write, a comment, a string or a member of the same name) keeps the rule silent.

Not flagged: an empty setter, a setter whose only statement is a `throw` (the usual
way to make a property read-only), overrides, setters with no written body (an `as Name` property
or an interface or abstract declaration), and getters.

An `override` setter is not flagged: ignoring writes is the usual way to implement a
read-only adapter or an "unsupported" stub of an interface property, and the signature is
dictated by the base type.

</details>
<details>
<summary>unused-ctor-params examples</summary>

Detects constructor parameters that are never assigned or used within the
constructor body.

A parameter is flagged when it does not appear as an identifier anywhere
inside the constructor body - i.e. it is declared but silently ignored:

```gosu
construct(name : String, value : int) {
  this._name = name    // OK - name is used
                       // VIOLATION - value is never referenced
}
```

Any reference to the parameter counts as "used": assignment to a field,
passing to a method, reading in an expression, etc.

```gosu
construct(name : String, value : int) {
  this._name = name
  this._value = value  // OK - both parameters used
}
```

A constructor with compile errors is skipped.

</details>
<details>
<summary>unused-local examples</summary>

Flags a local variable that is declared and never mentioned again.

```gosu
function report() {
  var total = 0          // Noncompliant: never used
  var name : String      // Noncompliant: never used
  var saved = save()     // Noncompliant: keep the call, drop the variable
  var used = 1
  print(used)            // Compliant
}
```

This rule is off by default. Turn it on with `--enable-rules unused-local`.

Any mention counts as a use, including a plain assignment, so a variable that is only ever
written (`var c = 1; c = 2`) is not reported. A read inside a lambda, an anonymous class or
a string template counts. When the initializer calls something or creates an object, the message
says to keep the call and remove only the variable, because deleting the whole line would delete
the side effect.

Not flagged: function parameters, fields, catch variables, for-each variables, variables
declared by a `using` statement, and any variable in the top level of a `.gsp`
program or `.gst` template (those can be supplied from outside).

</details>
<details>
<summary>unused-loop-index examples</summary>

Flags a `for` loop whose `index` or `iterator` clause declares a variable
that the loop body never reads.

```gosu
// Noncompliant: 'i' is never used
for (item in items index i) {
  process(item)
}

// Noncompliant: 'it' is never used
for (item in items iterator it) {
  process(item)
}

// Compliant
for (item in items index i) {
  process(item, i)
}
```

The clause is dead weight: Gosu has to keep a counter or an iterator alive for it. Remove the
clause, or use the variable. Any mention of the name in the body counts, even in a comment or a
string. A loop that declares both clauses and uses neither is reported twice, once per clause.

</details>
<details>
<summary>unused-private-member examples</summary>

Flags private fields and functions that are never read or called anywhere in their top-level class.

```gosu
class Example {
  private var _unused : String           // Noncompliant
  private function helper() : void { }   // Noncompliant: service.helper() is another method

  private var _cache : String            // Compliant: used below

  function doWork(service : Service) : void {
    this._cache = "value"
    service.helper()
  }
}
```

A use by an enclosing or nested class counts, and so does one in an annotation or a default parameter
value. A call counts only for the overload it targets.
Fields that back a property are not reported. A class declaring `$getProperty`,
`$setProperty`, `$invokeMethod` or a `Missing` form of these is skipped, as they
can reach members by name. Interfaces and enums are not checked.

</details>
<details>
<summary>unused-private-parameter examples</summary>

Flags a parameter of a private function that nothing in the function reads.

```gosu
class Report {
  // Noncompliant: 'unit' is never used
  private function format(value : int, unit : String) : String {
    return "" + value
  }

  // Compliant
  private function formatWithUnit(value : int, unit : String) : String {
    return value + " " + unit
  }
}
```

This rule is off by default because an unused parameter is sometimes deliberate (symmetry
with sibling functions). Turn it on with `--enable-rules unused-private-parameter`.

Only private functions (instance and static) are checked; a public function's signature is
API that callers outside the file may rely on. Not flagged: constructors (see
`unused-ctor-params`), a function referenced through a feature literal such as
`#helper(String)`, a function with any annotation (frameworks bind by reflection), an
empty or throw-only body (a stub), property accessors, and every function of a class that
declares a `$`-prefixed dynamic-dispatch method. To stay safe when types do not resolve,
any mention of the parameter's name in the body (a write, a comment, a string or a member of the
same name) keeps the rule silent.

The line reported is the function declaration, which starts at its first annotation or
modifier.

</details>
<details>
<summary>wrong-null-guard-operator examples</summary>

Flags a null guard whose operator is inverted, so the access runs exactly when the value is null, or
that comes after the access it should protect.

```gosu
// Noncompliant
if (name != null || name.length() > 3) { ... }   // right side runs only when name is null
if (name == null && name.length() > 3) { ... }
if (name == null) {
  print(name.length())                           // runs only when name is null
}
if (pet.Name == "Rex" && pet != null) { ... }    // checked too late

// Compliant
if (pet != null && pet.Name == "Rex") { ... }
if (name == null || name.length() > 3) { ... }
if (name != null && name.length() > 3) { ... }
if (name != null) {
  print(name.length())
}
```

Checked accesses are those that throw on null: method and block calls, property reads and array access. Not
flagged: `x?.foo()`, static calls, `for (e in x)`, Java getter-style calls such as
`getName()` (null-safe in Gosu), accesses inside a lambda, a variable assigned before the
access, and unresolved types. Fields are compared only between adjacent operands, and only
locals and parameters are followed into the block of `if (x == null)`. The
too-late check covers locals and parameters within one `||` / `&&` chain.

</details>

### declarations

| Token | Detects |
|-------|---------|
| `annotated-base` | Flags classes extending or implementing types with specified annotations *(disabled by default - activate with `--enable-rules annotated-base`)* |
| `constructor-calls-overridable` | Flags a constructor that calls a method a subclass could override, which runs before the subclass is initialized. |
| `deep-inheritance` | Flags classes with deep superclass chains (default: >5) or too many direct interfaces (default: >5). |
| `delegate-member-conflict` | Flags class methods that shadow delegate-synthesized forwarding methods. |
| `duplicate-delegate` | Flags multiple delegate fields that represent the same interface. |
| `enhancement-shadows-member` | Flags an enhancement member the enhanced type already has (never called), and a method that hides an enhancement method. |
| `final-type-bound` | Flags generic type parameters whose upper bound is a final class, making the parameter pointless. |
| `forbidden-extension` | Flags classes that extend a final or SPI-sealed Java base class directly. |
| `forbidden-imports` | Flags uses statements that import types from forbidden packages (supports wildcards like 'sun.*'). Requires 'packages' config key. *(disabled by default - activate with `--enable-rules forbidden-imports`)* |
| `forbidden-types` | Flags configured forbidden types in fields, locals, parameters, return types, instantiations and call receivers. *(disabled by default - activate with `--enable-rules forbidden-types`)* |
| `logger-static` | Flags logger fields that are not static (should be shared across instances). |
| `logger-string-arg` | Flags logger fields whose initializer passes a string literal argument (prefer class references or type tokens). |
| `missing-override-modifier` | Flags a method or property accessor that replaces an inherited member, or implements an interface method, without 'override'. Disabled by default. *(disabled by default - activate with `--enable-rules missing-override-modifier`)* |
| `mutable-static-field` | Flags non-final static var fields, a shared-state concurrency hazard. Disabled by default. *(disabled by default - activate with `--enable-rules mutable-static-field`)* |
| `prefer-stringbuilder` | Flags StringBuffer usage; prefer StringBuilder which avoids unnecessary synchronization in single-threaded code. |
| `public-field` | Flags public instance fields; prefer private fields with public getter/setter. |
| `raw-type` | Flags use of raw generic types without type parameters (e.g., 'List' instead of 'List<T>'). |
| `redundant-uses` | Flags a uses statement that is a duplicate or names a type already in scope by default. |
| `reusable-object-static` | Flags non-static class fields holding types that are expensive to construct and thread-safe, such as ObjectMapper or Pattern. |
| `static-concurrent-map` | Flags static ConcurrentHashMap fields with no remove/clear call; entries accumulate forever in long-running servers. |
| `static-hashmap` | Flags static HashMap/LinkedHashMap fields that are not thread-safe; prefer ConcurrentHashMap. |
| `static-map-forbidden-type` | Flags static Map fields storing forbidden types (e.g., request-scoped entities, sessions); configurable via forbiddenTypes. |
| `strbuf-char-ctor` | Flags 'StringBuffer'/'StringBuilder' initialized with a 'char' (uses ASCII value, not char). |
| `string-literal-arg` | Flags string literals and string constant fields passed to methods that also accept a feature literal (IPropertyInfo / IMethodInfo). Use a feature literal (#FeatureName) instead so the compiler validates the name. |
| `threadlocal-static` | Flags 'ThreadLocal' fields that are not static (should be shared, not per-instance). |
| `too-many-args` | Flags functions with more than the configured number of parameters (default: 5). |
| `unused-uses` | Flags a uses statement whose type name never appears elsewhere in the file. |

<details>
<summary>annotated-base details</summary>

Flags classes that extend or implement types marked with specified annotations
(e.g. `@Deprecated`, `@NonProductionUseOnly`), at any depth of the supertype and
interface hierarchy. The rule does nothing until the annotations are configured:
`--rule-config annotated-base:annotations=Deprecated,NonProductionUseOnly`

Names match whole annotation names: a simple name (`Deprecated`) in any package, a
qualified name (`java.lang.Deprecated`, which does not match Gosu's
`gw.lang.Deprecated`), or a glob with `*` (`Internal*`). `Internal`
alone does not match `@InternalApi`.

</details>
<details>
<summary>constructor-calls-overridable examples</summary>

Flags a constructor that calls a method a subclass could override.

When you create a subclass, its parent's constructor runs first, before the subclass has set
up its own fields. If that parent constructor calls an overridable method, Gosu runs the
subclass's version of the method while the subclass is still half built, so it can read fields
that are still `null` or zero. The bug is hard to spot because the parent class looks
fine on its own.

A call is fine when the method cannot be overridden: `private`, `final` or
`static`. Calls inside a block are also left alone, because the block runs later. A
constructor of a `final` class is never flagged, since nothing can subclass it.

Mirrors the Gosu compiler warning `MSG_CALLING_OVERRIDABLE_FROM_CTOR`, which is
normally only visible in an IDE. The rule adds the `final` class exemption and nothing else.

```gosu
class Base {
  construct() {
    init()                     // Noncompliant: a subclass can override init()
  }
  function init() { ... }
}

class Safe {
  construct() {
    init()                     // Compliant: private, cannot be overridden
  }
  private function init() { ... }
}
```

</details>
<details>
<summary>deep-inheritance examples</summary>

Flags classes with excessively deep inheritance chains or too many direct interfaces.

Deep inheritance hierarchies are fragile - changes to any level can cascade
unpredictably, and understanding the full behavior requires reading many files.
Many direct interfaces suggest a class is absorbing too many responsibilities.

The depth counts the Gosu classes above the class, plus one for the first Java superclass. The
superclasses of that Java class (the JDK's own exception hierarchy, for example) are not counted: the
author cannot remove them, so an exception class two Gosu levels below `IllegalArgumentException`
is depth 3, not 6.

The interface count is the interfaces written in the class's own `implements` clause (an
interface's `extends` clause), unresolved names included. Interfaces inherited from a superclass
and interfaces the compiler adds do not count. Nested classes are checked on their own.

Configuration: `--rule-config deep-inheritance:maxDepth=5,maxInterfaces=5`

```gosu
// Noncompliant (depth 6 with default maxDepth=5)
class G extends F { }  // F extends E extends D extends C extends B extends A

// Noncompliant (6 interfaces with default maxInterfaces=5)
class Kitchen implements Washable, Dryable, Storable, Countable, Measurable, Weighable { }

// Compliant
class OrderService extends AbstractService implements Auditable { }
```

</details>
<details>
<summary>delegate-member-conflict examples</summary>

Detects delegate fields whose constituent interface methods conflict with
explicitly declared methods in the same class. When a class both declares
a method and delegates an interface containing the same method signature (the name and the
parameter types, so an overload such as `doWork(int)` does not count),
the explicit method silently shadows the delegated one, which can mask bugs
if the delegation was intended to forward calls.

### Flagged
```gosu
class Wrapper implements IFoo {
  delegate _inner represents IFoo
  function doWork() : String { return "local" }   // conflicts with IFoo.doWork()
}
```

### Not flagged
```gosu
class Wrapper implements IFoo {
  delegate _inner represents IFoo
  function helper() : String { return "ok" }   // no conflict with IFoo
}
```

A member that two delegates of the class both supply is not reported: the compiler requires the
class to implement it explicitly (see `duplicate-delegate`).

</details>
<details>
<summary>duplicate-delegate examples</summary>

Detects two or more `delegate` fields that represent the same interface.
Gosu cannot pick one delegate to forward the shared members to, so the class has to implement
each shared member explicitly (a class that does not is rejected with "Delegate member
conflict"), and once it does, neither delegate forwards those members on its own - only the
explicit member runs. Two delegates for one interface are worth a second look.

Delegates are grouped by the interface's fully-qualified name, not its simple name -
two distinct interfaces that happen to share a simple name in different packages
(`com.example.billing.IFoo` vs. `com.example.shipping.IFoo`) are not duplicates.

A delegate whose interface does not resolve (it is missing from the classpath) is skipped:
two different missing interfaces look identical to the type system, so they cannot be compared.

### Flagged
```gosu
delegate _a represents IFoo
delegate _b represents IFoo   // duplicate-delegate
```

### Not flagged
```gosu
delegate _a represents IFoo
delegate _b represents IBar   // distinct interfaces - OK
```

</details>
<details>
<summary>enhancement-shadows-member examples</summary>

Flags an enhancement member that can never be called, and a method that hides an enhancement method.

**Shadowed member.** If the enhanced type already has a method or property of the same name
and parameters (including those from `Object`, such as `toString()`), the type's own
version always wins. A JDK upgrade can create this: Gosu's own `String.repeat(int)`
enhancement is shadowed on Java 11, and the two versions differ on negative counts. The rule checks
against the JDK it runs on, so analyze under the one you deploy on.

**Hidden enhancement method.** A class method with the same signature as an enhancement method
on a parent type makes the call depend on the variable's declared type. Rename one.

Mirrors the compiler warnings `MSG_CANNOT_OVERRIDE_FUNCTIONS_IN_ENHANCEMENTS`,
`MSG_CANNOT_OVERRIDE_PROPERTIES_IN_ENHANCEMENTS` and
`MSG_MASKING_ENHANCEMENT_METHODS_MAY_BE_CONFUSING`. Silent when the enhanced type cannot be
resolved.

```gosu
// Noncompliant
enhancement MyStringEnhancement : String {
  function length() : int { return 1 }       // String.length() always wins
  function toString() : String { return "x" } // Object.toString() always wins
}

// Compliant
enhancement MyStringEnhancement : String {
  function shoutLoudly() : String { return this.toUpperCase() + "!" }
}
```

</details>
<details>
<summary>final-type-bound examples</summary>

Detects generic type parameters whose upper bound is a `final` class.

A `final` class cannot be subclassed, so the only type that satisfies
`T extends SomeFinalClass` is `SomeFinalClass` itself - making the
type parameter pointless. The most common occurrences are typos like
`T extends Objects` (intending the root `Object`) and over-constrained
bounds like `T extends String` or `T extends Integer`.

Interface bounds (`T extends Comparable<T>`) and abstract class bounds
(`T extends Number`) are not flagged.

```gosu
// Noncompliant
class Processor<T extends String> { ... }
function identity<T extends Integer>(val : T) : T { return val }

// Compliant
class Sorter<T extends Comparable<T>> { ... }
function sum<T extends Number>(values : List<T>) : Double { ... }
```

</details>
<details>
<summary>forbidden-extension examples</summary>

Flags classes that directly extend a Java base class that is either final or
uses the SPI (Service Provider Interface) pattern, where direct subclassing
defeats the intended extension mechanism.

For JCA/JCE/JSSE classes, extend the corresponding SPI base instead and
register your implementation via the provider mechanism.

Configuration: `--rule-config forbidden-extension:extraForbidden=FQN:guidance,...`
Use `disableDefaults=true` to replace the built-in list entirely.

```gosu
// Noncompliant
class MyDigest extends MessageDigest {
  // should extend MessageDigestSpi and register as a JCA provider
}

// Compliant
class MyDigest extends MessageDigestSpi {
  // correct SPI extension point
}
```

</details>
<details>
<summary>forbidden-imports details</summary>

Detects `uses` statements that import types from forbidden packages.

Useful for enforcing architectural constraints, such as:

  - Preventing use of internal APIs (e.g., `sun.*`)
  - Enforcing isolation of modules (e.g., no servlet imports in core)
  - Discouraging deprecated libraries (e.g., `javax.servlet.*`)

Supports wildcard patterns with `*` (e.g., `java.awt.*`, `sun.misc.*`).

Configuration: `--rule-config forbidden-imports:packages=sun.*,javax.servlet.*`

This is an opt-in rule because forbidden packages are project-specific.
If no packages are configured, a warning is logged once and the rule skips all processing.

</details>
<details>
<summary>forbidden-types examples</summary>

Flags configured forbidden types in declarations, instantiations and call receivers.

This is an opt-in architectural rule for projects that want a deny list of APIs or types
that should not appear in normal application code, such as Java serialization streams,
low-level security primitives, or framework-internal classes.

Checked: field types and field initializers, local variables (written or inferred type, so
a block local's type also covers its parameters), function and constructor parameters,
function return types, `new` expressions, and the receiver of a method call
(`Runtime.getRuntime()`, `openStream(bytes).readObject()`), also in the arguments of
a Gosu annotation. A call on a local,
parameter or field of this file that was already reported is not reported again, and one
line reports each type once. A `for` loop or `catch` variable is not checked
where it is declared, so each call on it is reported instead.

Not checked: the type of an annotation, interface and abstract method signatures (they have no body), and static calls
on a type that does not resolve.

Configuration:
`--rule-config forbidden-types:forbiddenTypes=ObjectInputStream,ObjectOutputStream`

Patterns match whole type names, never a part of one:

  - a simple name matches that type in any package: `ObjectInputStream`
  - a qualified name matches that type: `java.io.ObjectInputStream`, or
      `Map.Entry` for `java.util.Map.Entry`
  - `*` makes a glob, allowed anywhere: `java.io.*` for a package,
      `java.io.Object*` for a prefix, `*Stream` for simple names

So `java.lang.Runtime` does not flag `java.lang.RuntimeException`; write
`java.lang.Runtime*` to ban both. A type counts wherever it appears in a declared
type: `List<ObjectInputStream>`, `ObjectInputStream[]` and a block that takes one
are all flagged for `ObjectInputStream`.

An unresolved type is matched by the name written in source, so a type written as
`Pet` does not match `com.example.petstore.Pet` when its jar is missing. List the
simple name too if code is linted without the full classpath.

If no `forbiddenTypes` are configured, a one-time warning is logged and the rule
reports nothing.

### Hierarchy-aware matching (opt-in)

By default a subtype is not flagged: `class MyDirectoryClient implements javax.naming.directory.DirContext` evades a ban on `javax.naming.directory.DirContext`.
Set `checkHierarchy=true` to also flag a type that is a subtype or implementor of a
configured type. It applies to patterns that name a type on the classpath, not to globs:
`--rule-config forbidden-types:forbiddenTypes=javax.naming.directory.DirContext,checkHierarchy=true`

```gosu
// Noncompliant with forbiddenTypes=ObjectInputStream
function readPet(s : ObjectInputStream) : Object {
  return s.readObject()
}

// Compliant
function readPet(s : InputStream) : int {
  return s.read()
}
```

</details>
<details>
<summary>logger-string-arg examples</summary>

Flags logger fields whose initializer passes a string literal anywhere in its call chain.
Logger categories should be class references or type tokens, not plain strings - using a
string makes the category stringly-typed and invisible to rename refactoring.

```gosu
// Noncompliant - string used where a class reference is expected
var _logger = MyFramework.LOGIN.createSubLogger("LoginHelper")

// Compliant - class reference used instead
var _logger = MyFramework.LOGIN.createSubLogger(LoginHelper)
```

</details>
<details>
<summary>missing-override-modifier examples</summary>

Flags a member that replaces an inherited member without the `override` modifier.

Gosu lets a child class replace a parent's method, property accessor, or an interface method
without writing `override`. That compiles, but it removes a safety net: with the keyword,
renaming or deleting the parent member makes the child fail to compile; without it, the child's
method quietly becomes a new, unrelated one and the old behavior silently stops being
overridden. Writing `override` also tells the reader the method is called through the
parent type.

Constructors, overloads that take a different parameter list, and genuinely new members are
not flagged. Methods inherited from `Object` (`toString`, `equals`,
`hashCode`) and methods implementing an interface are flagged, as the compiler does.

Mirrors the Gosu compiler warning `MSG_MISSING_OVERRIDE_MODIFIER`, which is normally
only visible in an IDE.

```gosu
class Base { function greet() : String { return "hi" } }

class Child extends Base {
  function greet() : String { ... }            // Noncompliant: add 'override'
  override function greet() : String { ... }   // Compliant
}
```

</details>
<details>
<summary>mutable-static-field examples</summary>

Flags a `static var` field that is not declared `final`. A static field is shared
by every request thread in the JVM, so a reassignable one is a common source of races and of
state leaking from one request to the next.

```gosu
// Noncompliant - shared, reassignable state
static var _retryCount : int = 0
static var _lastRun : Date

// Compliant - the reference cannot change
static final var DEFAULT_PORT : int = 8080

// Compliant - not shared across threads by construction
var _retryCount : int = 0

// Not reported here - UPPER_SNAKE_CASE names belong to mutable-constant
static var MAX_RETRY : int = 3
```

Disabled by default. Plenty of legitimate code has a non-final static field
(lazy singletons, counters, caches, registries), and this rule does not try to tell those
apart. Enable it with `--enable-rules mutable-static-field`, and silence an intentional
case with `@SuppressWarnings("gslint:mutable-static-field")` on the field or the class.

The check ignores the field's type, so a `static var` holding a thread-safe object
such as `AtomicInteger` is still reported: the reference itself can be reassigned.
A `static final` field holding a mutable object is not reported here; the type-based
rules such as `static-hashmap` cover that.

</details>
<details>
<summary>prefer-stringbuilder examples</summary>

Flags use of `StringBuffer` and recommends `StringBuilder` instead.

`StringBuffer` synchronizes every method on the instance monitor, which adds
overhead that is wasted in the overwhelmingly common case where the buffer is not
shared across threads. `StringBuilder` has an identical API but no
synchronization, making it faster in single-threaded code.

Only flag `StringBuffer` - not `StringBuilder` - since StringBuilder
is already the preferred type.

### Flagged
```gosu
private var _buf : StringBuffer             // class field
var buf : StringBuffer = new StringBuffer() // local variable declaration
return new StringBuffer()                   // return without assignment
method(new StringBuffer())                  // argument without assignment
```

### Not flagged
```gosu
new StringBuilder()
var sb = new StringBuilder()
```

</details>
<details>
<summary>public-field examples</summary>

Detects class-level variables that are declared `public` instead of being
exposed through a private backing field with a `public` property accessor
(the idiomatic Gosu pattern).

### Flagged - bare public field
```gosu
public class Greeter {
  public var FirstName : String   // Noncompliant
}
```

### Not flagged - private field exposed via property alias
```gosu
public class Greeter {
  private var _firstName : String as FirstName   // OK
}
```

A private, internal or protected field is not reported, with or without an
`as PropertyName` clause: the rule only fires on fields that are explicitly `public`.

Static fields are not reported: the rule is about instance state, and a public constant such as
`public static final var MAX_ITEMS : int = 10` has no property form. A public static that can be
reassigned is covered by `mutable-constant` (UPPER_SNAKE_CASE names) or
`mutable-static-field` (other names, disabled by default).

</details>
<details>
<summary>raw-type examples</summary>

Detects class-level fields whose declared type is a generic class or interface
but is written without type parameters - a raw type.

### Flagged - raw type (no type arguments)
```gosu
private var _items : List          // Noncompliant - raw List
private var _lookup : Map          // Noncompliant - raw Map
```

### Not flagged - properly parameterised or non-generic
```gosu
private var _items : List<String>  // OK - fully parameterised
private var _name  : String        // OK - String is not a generic type
private var _count : int           // OK - primitive
```

Gosu's `Type` is exempt, and a raw type used as a type argument
(`Map<String, List>`) is not reported.

</details>
<details>
<summary>redundant-uses examples</summary>

Flags a `uses` statement that changes nothing: an exact duplicate of an earlier
statement, a type from the file's own package, or a type from a package Gosu already searches
(`gw.lang`, `java.lang`, `java.util`, `dynamic`).

```gosu
// Noncompliant
uses java.util.ArrayList    // java.util is searched by default
uses java.util.ArrayList    // duplicate
uses example.Helper         // same package as this file

// Compliant
uses java.sql.Date          // java.sql is not searched by default
```

An exact duplicate is reported unless its type does not resolve. The other two cases are
reported only when removing the statement cannot change what a name means. An explicit
`uses` outranks a same-named type in the file's own package or in an earlier default
package, so such a statement is kept. The rule stays silent when it cannot be sure: a nested
type (`uses java.util.Map.Entry`), a wildcard statement, feature-space statements
(`uses java.lang.Math#*`), a type that does not resolve, another explicit `uses`
of the same simple name, and every statement of a file that has a wildcard `uses` or
`--additional-default-packages` (a missing jar could hide a type that shadows the name).
The own-package check trusts the source roots; a same-named type that lives only in a jar
missing from the classpath is not seen.

This rule asks "does the statement change resolution"; `unused-uses` asks "is the name
written anywhere". A duplicate that is also unused is reported by both.

</details>
<details>
<summary>reusable-object-static examples</summary>

Flags non-static fields holding a reusable object that is expensive to build and thread-safe, such
as `ObjectMapper` or `Pattern`. Declare it `static` so it is created once.

Reported only when `static` would not change the meaning: the field has an initializer that
reads no instance state, and it is `final`, or `private` and never reassigned in the
file (with no writable `as` property).

Configuration:

  - `extraTypes` - additional thread-safe types (comma-separated names), for example
      `ExecutorService`, `DataSource` or `Validator`
  - `disableDefaults=true` - use only `extraTypes`
  - `excludeAnnotations` - skip classes with these annotations (e.g. `Singleton`)
  - `excludeBaseClasses` - skip classes extending these (e.g. `BasePlugin`)

```gosu
// Noncompliant
class MyService {
  var mapper : ObjectMapper = new ObjectMapper()
}

// Compliant
class MyService {
  static var mapper : ObjectMapper = new ObjectMapper()
}
```

</details>
<details>
<summary>static-concurrent-map examples</summary>

Flags `static` `ConcurrentHashMap` fields that a function writes to (`put`,
`compute`, `merge` and the like) while no function of the class calls `remove`,
`clear` or `removeIf` on them. Such a cache grows
for the life of the server; consider Guava `Cache` or Caffeine, which can expire entries.

```gosu
// Noncompliant - entries are added and never evicted
static var _sessionCache : ConcurrentHashMap<String, Session>
function remember(id : String, s : Session) { _sessionCache.put(id, s) }

// Compliant
var _localCache : ConcurrentHashMap<String, Object>      // not static
static var _codes : ConcurrentHashMap<String, Integer> = buildCodes()  // never written to
static var _tokens : ConcurrentHashMap<String, Token>    // evicted below
function invalidate(key : String) { _tokens.remove(key) }
```

</details>
<details>
<summary>static-hashmap examples</summary>

Flags `static` fields whose declared type is `HashMap` or
`LinkedHashMap`. Neither class is thread-safe: concurrent
reads and writes against a shared static instance can corrupt internal state
(infinite loops during resize, lost entries, stale reads) with no exception
to signal the failure.

Static fields are implicitly shared across every thread that touches the
class, so any non-thread-safe collection stored in one is a latent
concurrency bug. `ConcurrentHashMap` offers the
same `Map` API with full thread-safety and is the intended replacement.

### Flagged
```gosu
static var CACHE : HashMap<String, String> = new HashMap<String, String>()        // static-hashmap
static var INDEX : LinkedHashMap<String, Integer> = new LinkedHashMap<String, Integer>()  // static-hashmap
```

A field declared as the `Map` interface is reported too when its initializer is
`new HashMap(...)` or `new LinkedHashMap(...)`: the usual way to write it is
`static var REGISTRY : Map<String, String> = new HashMap<String, String>()`. Only an explicit
`new` is followed; a factory call, a later assignment in a static block and a Gosu map literal
(`= { "a" -> "b" }`, the way a constant lookup table is written) are not.

### Not flagged
```gosu
static var CACHE : ConcurrentHashMap<String, String> = new ConcurrentHashMap<String, String>()
static var LOOKUP : Map<String, String> = new ConcurrentHashMap<String, String>()
var localCache : HashMap<String, String> = new HashMap<String, String>()  // instance field - not shared across threads
```

The rule stays silent when the declared type does not resolve.

</details>
<details>
<summary>static-map-forbidden-type examples</summary>

Flags `static` Map fields whose key or value type matches a configured forbidden type. A
static Map outlives the request, so request-scoped objects (entities, sessions, connections) held
in it leak. Local and instance maps are not flagged.

No forbidden types by default: the rule fires only when configured:
`--rule-config static-map-forbidden-type:forbiddenTypes=IEntity,HttpSession,com.example.entity.*`

Entries match whole type names: a simple name (`IEntity`) in any package, a qualified name
(`javax.servlet.http.HttpSession`), or a glob with `*` anywhere (`com.example.entity.*`
for a package, `*Entity` for simple names). `Entity` alone does not match
`UserEntity`. A subtype is missed unless you add `checkHierarchy=true`, which also flags
subtypes and implementors of a configured type that is on the classpath. A type that does not
resolve is matched by its name as written, so an unqualified `UserEntity` does not match
`com.example.entity.UserEntity` when its jar is missing.

```gosu
// Noncompliant
static var cache : HashMap<String, IEntity> = new HashMap<String, IEntity>()
static var sessions : Map<String, HttpSession> = new HashMap<String, HttpSession>()

// Compliant
static var names : HashMap<String, String> = new HashMap<String, String>()
var localMap : HashMap<String, IEntity> = new HashMap<String, IEntity>()  // not static
```

</details>
<details>
<summary>strbuf-char-ctor examples</summary>

Detects `new StringBuffer(char)` and `new StringBuilder(char)` constructions.

The `StringBuffer(int)` and `StringBuilder(int)` constructors accept an
initial capacity. Since `char` widens silently to `int` on the JVM,
passing a `char` literal or a `char`-typed expression compiles without error
but produces an empty buffer whose initial capacity equals the character's Unicode
code-point - not a buffer pre-loaded with that character.

### Flagged
```gosu
new StringBuffer('A')        // char literal → capacity 65, not content "A"
new StringBuilder('\n')      // char literal → capacity 10, not a newline buffer
var c : char = 'X'
new StringBuffer(c)          // char variable → widened to int capacity
```

### Not flagged
```gosu
new StringBuffer("A")        // String constructor - correct
new StringBuffer(128)        // explicit int capacity - intentional
new StringBuffer()           // no-arg constructor - fine
```

</details>
<details>
<summary>string-literal-arg examples</summary>

Flags string literals and static string members ("constant fields") passed to methods that also accept a
feature literal (`Item#FirstName`). When a method is overloaded to accept both a
`String` and a feature-info type (`IPropertyInfo`, `IMethodInfo`, etc.),
passing a plain string bypasses compile-time name validation. Use a feature literal instead
so the compiler verifies the feature name exists.

```gosu
// Noncompliant - string literal bypasses compile-time validation
item.getDeclaredMethod("FirstName")

// Noncompliant - string constant is equally stringly-typed
item.getDeclaredMethod(FieldNames.FIRST_NAME)

// Compliant - feature literal is validated at compile time
item.getDeclaredMethod(Item#FirstName)
```

Config: `extraFeatureTypes` (comma-separated type-name suffixes treated as feature
types), `literalSeverity` (default `medium`) and `constantSeverity`
(default `info`).

</details>
<details>
<summary>too-many-args examples</summary>

Detects functions that declare more parameters than the configured limit.

Functions with too many parameters are a code-smell: they typically indicate
that the method is doing too much, or that a parameter object should be introduced.

The default limit is 5; change it with the `maxArgs` config key.
Constructors are checked only with `checkConstructors=true`. Abstract functions and
interface method declarations are not checked.

### Not flagged (at default limit of 5)
```gosu
function doSomething(param1 : int, param2 : int, param3 : int,
                     param4 : String, param5 : long) { ... }  // OK - exactly 5
```

### Flagged
```gosu
function doTooMuch(a : int, b : int, c : int,
                   d : String, e : long, f : boolean) { ... }  // VIOLATION - 6 args
```

### Not flagged - overriding functions

Functions that override a supertype method are exempt: the signature is dictated
by the supertype contract, so the implementor has no freedom to reduce the argument
count.

</details>
<details>
<summary>unused-uses examples</summary>

Flags a `uses` statement whose type name never appears in the rest of the file.

Detection is lexical and conservative: an import is reported only when its simple name
(the last segment, e.g. `ArrayList` for `java.util.ArrayList`) is not written
anywhere else in the file. Any identifier with that name counts as a use, including one in a
comment or Javadoc `{@link}`, in a string literal, or inside a fully-qualified name, so
the rule can miss an unused import but does not report a used one.

Not flagged: wildcard imports (`uses java.util.*`) and feature-space imports
(`uses java.lang.Math#*`), whose members are used without naming the type.

```gosu
// Noncompliant
uses java.util.ArrayList
class A {
  var _names : List<String>
}

// Compliant
uses java.util.ArrayList
class A {
  var _names = new ArrayList<String>()
}
```

</details>

### duplication

| Token | Detects |
|-------|---------|
| `redundant-block-code` | Flags unnecessary code blocks that could be removed without changing behavior. |

### exceptions

| Token | Detects |
|-------|---------|
| `catch-null-reference` | Flags catch blocks that catch 'NullPointerException' or 'NullReferenceException'. |
| `catch-throwable` | Flags catch blocks that catch exactly 'Throwable' or 'Error' without rethrowing the caught exception. |
| `debug-only-catch` | Flags catch blocks containing only debug/trace log calls, which are (usually) silent in production and equivalent to empty catches. |
| `empty-catch` | Flags catch blocks with no statements (swallowed exceptions). |
| `empty-finally` | Flags finally blocks with no meaningful statements. |
| `exception-message-check` | Flags code that inspects exception message text (e.getMessage().contains(...)) - use specific exception subclasses or error codes instead. |
| `exception-not-thrown` | Flags 'new SomeException(...)' written as a statement without 'throw'. |
| `exception-swallowed-in-finally` | Flags return or throw inside finally blocks that silently discard propagating exceptions. |
| `print-stack-trace` | Flags Throwable.printStackTrace() calls; use a logging framework instead. |
| `rethrow-catch` | Flags redundant 'catch'/'rethrow' patterns that should use 'throws' instead. |
| `too-many-throws` | Flags functions whose body throws more than the configured number of distinct exception types (default: 3). |

<details>
<summary>catch-null-reference examples</summary>

Flags `catch` blocks that catch `NullPointerException` or
`NullReferenceException`.

Catching a null-reference exception almost always masks a programming
error (an unexpected null). The correct fix is to guard with an explicit
`!= null` check, use the null-safe operator (`?.`), or use the
elvis operator (`?:`) before the value is dereferenced.

Example violation:
```gosu
try {
  var name = getRecord().Name   // may be null
} catch (e : NullPointerException) {  // VIOLATION - hide the bug instead of fixing it
  // ...
}
```

Preferred alternatives:
```gosu
var record = getRecord()
if (record != null) { var name = record.Name }

var name = getRecord()?.Name        // null-safe call
var name = getRecord()?.Name ?: ""  // elvis fallback
```

</details>
<details>
<summary>catch-throwable examples</summary>

Flags `catch` blocks that catch exactly `Throwable` or `Error`.

Both types also cover `OutOfMemoryError`, `StackOverflowError` and
`LinkageError`. Code almost never recovers from those, and swallowing them turns a loud
failure into silent corruption. Catch the specific exception you can handle instead.

Only the exact types are flagged: `Exception`, `OutOfMemoryError`,
`AssertionError` and other subclasses are not. A catch is also left alone when it ends by
propagating the caught object - either `throw e` or a wrapper that keeps it as the cause,
`throw new X("context", e)` - because nothing is swallowed. A throw that drops the cause,
or one inside an `if`, does not count.

The wrapper exemption is a heuristic: the rule sees that `e` is passed to the
constructor, not that the constructor keeps it. A custom exception that accepts a
`Throwable` and discards it is still treated as wrapped.

```gosu
// Noncompliant
try {
  doWork()
} catch (e : Throwable) {
  log(e)                     // swallows OutOfMemoryError too
}

// Compliant
try {
  doWork()
} catch (e : Throwable) {
  cleanup()
  throw e                    // rethrown
}

try {
  doWork()
} catch (e : Throwable) {
  throw new RuntimeException("doWork failed", e)   // wrapped, cause kept
}
```

</details>
<details>
<summary>debug-only-catch examples</summary>

Flags catch blocks that contain only `log.debug()` or `log.trace()` calls.

Debug and trace logging is typically disabled in production, so a catch block that
contains only these calls is functionally silent - identical to an empty catch block
from a diagnostic perspective. The `empty-catch` rule does not fire on these
because they contain a method call, but the exception is still effectively swallowed.

### Flagged
```gosu
} catch (e : Exception) {
  log.debug("parse failed: " + e.getMessage())  // VIOLATION: silent in production
}
```

### Not flagged
```gosu
} catch (e : Exception) {
  log.warn("parse failed", e)   // OK: warn/info/error visible in production
}
} catch (e : Exception) {
  log.debug("rethrowing", e)
  throw new RuntimeException(e) // OK: throw is meaningful regardless of log level
}
```

An empty block is left to `empty-catch`. A `throw`, `return`,
assignment or any other method or block call makes the block meaningful, as does a
`continue` or `break` that leaves the block; a variable declaration alone does not. A receiver counts
as a logger when a word of its type name (or of the receiver's name, if the type does not resolve)
is "log", "logger" or "logging", so a `Dialog` or `ProductCatalog` does not.

</details>
<details>
<summary>empty-catch examples</summary>

Flags `catch` blocks that do not handle the exception: empty ones, and ones holding only
variable declarations (`var msg = e.getMessage()`). A throw, return, continue, break, method or block
call statement or assignment counts as handling.

**Configuration**; only comments inside the braces count:

  - `allowCommentedCatch=true` - a block holding only comments is not flagged.
  - `allowedCommentPatterns=expected,intentional` - allow only comments containing one of
      these substrings (case-insensitive); `allowCommentedCatch` is then ignored.

A block with do-nothing declarations is always flagged. See `empty-control-body` for
`if` and loop bodies.

```gosu
// Noncompliant
try { load() } catch (e : IOException) { }
try { load() } catch (e : IOException) { var msg = e.Message }

// Compliant
try { load() } catch (e : IOException) { LOG.warn("load failed", e) }
try { load() } catch (e : IOException) { throw new RuntimeException(e) }
```

</details>
<details>
<summary>empty-finally examples</summary>

Detects empty `finally` blocks in Gosu source files.

A finally block is considered empty (a violation) when it contains no meaningful
cleanup action. This includes both syntactically empty blocks and blocks that contain
only variable declarations with no effect on external state.

**Syntactically empty:** null body, no-op, or statement list with no statements.

**Semantically empty:** Contains only variable declarations (e.g.,
`var msg : String = "done"`), which declare local storage but perform no
observable cleanup. A finally block with no meaningful action is dead code -
it should either perform cleanup (close a resource, update state, log) or be removed.

**What counts as meaningful:**

  - Any method or block call - e.g. `stream.close()`, `logger.info(...)`
  - Any assignment - e.g. updating a flag or field
  - `throw` or `return` (unusual in finally but still meaningful)

```gosu
// Noncompliant - empty finally block
try {
  parse()
} finally {
}

// Compliant - finally performs cleanup
try {
  parse()
} finally {
  stream.close()
}
```

</details>
<details>
<summary>exception-message-check examples</summary>

Flags code that inspects the text of an exception message, e.g. via
`e.getMessage().contains("timeout")` or `e.Message.startsWith("DB:")`.

Exception message strings are not a stable API. They can change across library
versions, differ by JVM vendor, or be localised. Branching on their content couples
your code to an opaque implementation detail. The correct alternative is to catch a
more specific exception subclass, check a structured error code on the exception, or
ask the throwing code to surface the condition through a typed API.

Flagged string-inspection methods: `contains`, `startsWith`,
`endsWith`, `indexOf`, `lastIndexOf`, `matches`,
`equals`, `equalsIgnoreCase`, also after
`toLowerCase`, `toUpperCase`, `trim` or `strip`.

Flagged message accessors: `getMessage()`, `getLocalizedMessage()`,
`toString()` (Java-style calls) and the equivalent Gosu property forms
`Message` and `LocalizedMessage`.

```gosu
// Noncompliant
catch (e : Exception) {
  if (e.getMessage().contains("timeout")) {
    retry()
  }
}

// Compliant - catch a specific subclass
catch (e : SocketTimeoutException) {
  retry()
}

// Compliant - use a structured error code on the exception
catch (e : AppException) {
  if (e.getErrorCode() == ErrorCode.TIMEOUT) {
    retry()
  }
}
```

</details>
<details>
<summary>exception-not-thrown examples</summary>

Flags `new SomeException(...)` written as a statement without `throw`: the object
is built and dropped, so the error path silently continues.

```gosu
// Noncompliant: the exception is created and discarded
function check(x : int) {
  if (x < 0) {
    new IllegalArgumentException("negative")
  }
}

// Compliant
function check(x : int) {
  if (x < 0) {
    throw new IllegalArgumentException("negative")
  }
}
```

Not flagged: `throw new X()`, `return new X()`, `var e = new X()`,
`new X().initCause(c)` and any other call chained on the construction, a construction used
as an argument, an expression-bodied lambda that returns the exception, a class that is not a
`Throwable`, and an exception whose class does not resolve on the classpath.

A custom exception whose constructor deliberately logs or registers itself makes a bare
`new` meaningful; such a statement is reported anyway, so suppress it with
`@SuppressWarnings("gslint:exception-not-thrown")`.

</details>
<details>
<summary>exception-swallowed-in-finally examples</summary>

Flags `return` or `throw` statements inside `finally` blocks.

A `return` or `throw` in a `finally` block silently discards
any exception propagating from the `try` or `catch` block. The original
failure disappears with no trace, making bugs extremely hard to diagnose. A `throw`
caught by a nested `try`/`catch` inside the `finally`, and statements inside
lambdas, are not flagged.

```gosu
// BAD - the IOException from the try block is silently discarded
function readFile(path : String) : String {
  try {
    return FileUtil.readFile(path)  // throws IOException
  } finally {
    return ""                        // swallows the exception
  }
}
```

</details>
<details>
<summary>print-stack-trace examples</summary>

Flags calls to `Throwable.printStackTrace()`, which writes the stack trace
directly to `System.err` and bypasses any configured logging framework. The
receiver must resolve to `java.lang.Throwable` (or a subtype), or be the parameter of a
`catch` whose exception type does not resolve - a domain type
that happens to define its own `printStackTrace()` method is not flagged, and neither is an
overload a subclass adds with other parameters, such as `printStackTrace(tag : String)`.

In production code, stack traces should be passed to a logger so that they
respect log-level configuration, go to the correct appender/sink, and are
included in structured log output (e.g. JSON). Using `printStackTrace()`
sends output to stderr regardless of whether debug logging is enabled.

```gosu
// Noncompliant
} catch (e : Exception) {
  e.printStackTrace()
}

// Compliant
} catch (e : Exception) {
  log.error("operation failed", e)
}
```

Config, for code where these calls are intended, such as a command line tool (both empty by default):

  - `allowedPackages` - comma-separated glob patterns matched against the package name
  - `allowedClasses` - comma-separated glob patterns matched against the class name,
      fully-qualified or simple. Classes nested in an allowed class, named or anonymous, are
      allowed too. A program is allowed by its file name.

A `*` matches any text, but the dot before it is literal: `petstore.cli.*` covers
subpackages only, and `petstore.cli*` covers `petstore.cli` as well.

</details>
<details>
<summary>rethrow-catch examples</summary>

Detects `catch` blocks that do nothing except rethrow the caught exception.

A catch block is flagged when its body consists solely of a single
`throw` statement that references the catch parameter - i.e. it adds no
logging, wrapping, or other meaningful action before propagating the exception:

```gosu
try {
  doSomething()
} catch (ex : Exception) {
  throw ex          // VIOLATION - pure rethrow, no value added
}
```

Only the last `catch` of a `try` is checked: an earlier pure rethrow keeps a
later clause from handling that type.

Catch blocks that wrap the exception before rethrowing are not flagged:

```gosu
} catch (ex : Exception) {
  throw new RuntimeException("context", ex)   // OK - adds wrapping
}
```

</details>
<details>
<summary>too-many-throws details</summary>

Flags functions that throw more than 3 distinct
exception types in their body.

A function that throws many different exception types has a complex,
hard-to-handle API. Callers must anticipate and handle each type separately,
and the function itself is often doing too much work. The recommended fix is
to split the function or introduce a common exception base type.

Types are counted by identity: the fully qualified name of each `throw`
expression's static type, for `throw new X()`, `throw e` and
`throw wrap(e)` alike. Two classes that share a simple name in different packages
are two types, and one type thrown under its simple and its qualified spelling is one. All
throws whose type does not resolve share a single "unresolved" entry, so a partial classpath
cannot inflate the count. Gosu has no `throws` clause; the rule counts the types that
the function body throws.

Configuration: `--rule-config too-many-throws:maxThrows=5`

</details>

### expansion

| Token | Detects |
|-------|---------|
| `chained-expansion` | Flags member expansion ('*.') operators where the root is also a '*.' expression. |
| `expansion-result-unused` | Flags member expansion ('*.') results that are computed but not used. |
| `expansion-void-call` | Flags member expansion ('*.') calls on void methods (returns nothing to expand). |

<details>
<summary>chained-expansion examples</summary>

Flags chained member-expansion (`*.`) calls, e.g.:
```gosu
words*.toUpperCase()*.toLowerCase()   // Noncompliant - chained *.
people*.Manager*.Name                 // Noncompliant - chained *.
```

A single `*.` is idiomatic and fine:
```gosu
words*.toUpperCase()                  // OK
people*.Name                          // OK
```

Chaining produces implicit intermediate arrays and obscures data flow.
The fix is to extract the intermediate result to a named variable:
```gosu
var upper = words*.toUpperCase()
var lower = upper*.toLowerCase()
```

A violation fires when a `*.` operator is applied to a value that
is itself the result of another `*.` operator - covering both property
expansion (`*.Name`) and method expansion (`*.toUpperCase()`).

</details>
<details>
<summary>expansion-result-unused examples</summary>

Flags `*.method()` calls where the method returns a non-void value
that is immediately discarded (the call is used as a statement).

```gosu
items*.transform()        // Noncompliant - String[] result is thrown away
```

This usually means the developer forgot to assign the result, or intended
a side-effect loop and should use `for/in` instead:
```gosu
var results = items*.transform()   // OK - result is used
return items*.transform()          // OK - result is returned
```

Void expansion calls are out of scope here - they are handled by
the `expansion-void-call` rule.

Calls whose target method cannot be resolved (for example on an unknown receiver type)
are skipped conservatively to avoid false positives.

</details>
<details>
<summary>expansion-void-call examples</summary>

Flags `*.method()` calls where the method returns `void`.

```gosu
items*.process()          // Noncompliant - void *. call; use for/in
```

Void expansion creates a hidden implicit array that is immediately discarded,
and the side-effect intent is clearer as an explicit loop:
```gosu
for (item in items) { item.process() }   // OK
```

Calls whose target method cannot be resolved (for example on an unknown receiver type)
are skipped conservatively to avoid false positives.

</details>

### flow

| Token | Detects |
|-------|---------|
| `blank-line-before-else` | Flags else/else-if clauses separated from the closing '}' by a blank line. |
| `complex-boolean` | Flags boolean expressions with too many operators (default threshold: 3). |
| `constant-branch` | Flags if/else, ternary, and switch statements whose condition references configured constants. *(disabled by default - activate with `--enable-rules constant-branch`)* |
| `duplicate-branch-code` | Flags if/else branches with identical or near-identical code blocks. |
| `duplicate-condition` | Flags if/else-if chains where the same condition appears more than once. |
| `empty-control-body` | Flags if/else/while/do/for bodies with no statements (including a stray ';'). |
| `logical-and-style` | Flags every use of '&&'; Gosu's idiom is 'and'. |
| `logical-or-style` | Flags every use of '\|\|'; Gosu's idiom is 'or'. |
| `loop-runs-once` | Flags a loop whose body always ends in return, break or throw on its first pass. |
| `missing-braces` | Flags 'if'/'else' bodies not wrapped in braces (can cause statement-merging bugs). |
| `prefer-safe-navigation` | Flags null-guard chains that can be simplified using Gosu's '?.' safe-navigation operator. |
| `redundant-condition` | Flags 'if' conditions that always evaluate the same way, or boolean comparisons that can be simplified. |
| `single-case-switch` | Flags switch statements with only one case clause - replace with an if statement. |
| `switch-case-fallthrough` | Flags a switch case whose last statement does not always end it, so execution falls into the next case. |
| `switch-default` | Flags 'switch' statements missing a 'default' branch. |
| `switch-exhaustiveness-check` | Flags a switch over an enum that omits both a default clause and one or more enum constants. |
| `too-many-comparisons` | Flags conditions with too many comparison operators (default threshold: 3). |
| `too-many-returns` | Flags functions with more than the configured number of 'return' statements (default: 5). |
| `while-literal-condition` | Flags while(true) (infinite loop) and while(false) (dead code) loop conditions. |

<details>
<summary>blank-line-before-else examples</summary>

Flags an `else` or `else if` clause that is separated from the closing
`}` of its `if` body by one or more blank lines.

A blank line between `}` and `else` visually disconnects the two
halves of the conditional and suggests they are unrelated, making the code harder
to follow. The `else` should either share the same line as the closing brace
(K&R style) or appear on the very next line (Allman style):

### Flagged
```gosu
if (cond) {
  doA()
}
                 // ← blank line: VIOLATION
else {
  doB()
}
```

### Not flagged
```gosu
if (cond) { doA() } else { doB() }   // K&R same-line - OK

if (cond) {
  doA()
}
else {                               // Allman next-line - OK
  doB()
}

if (cond) {
  doA()
} else if (other) {                  // K&R else-if - OK
  doC()
}
```

Flagged only when the line that ends the `if` body begins with a closing brace. A comment
on a line between that line and the `else` keeps the two attached, so nothing is flagged.

</details>
<details>
<summary>complex-boolean examples</summary>

Flags boolean expressions with too many `and`/`or` operators.

Each `and` or `or` operator in a single condition is counted.
When the count exceeds 3 the expression is
flagged. Set the threshold with `--rule-config complex-boolean:maxOperators=2`.

Checked statement types: `if` / `else if`, `while`, `do-while`,
`switch` (discriminant), `return`, local `var` initializers, and
assignment statements.

Exemption: a condition that is nothing but a flat chain of named flags, all joined by the
same operator (`and` only, or `or` only), is not counted, up to
8 operands (configurable with key `"maxBareOperands"`;
0 turns the exemption off). Each flag may be negated with `not`. This rewards the
recommended fix below. Mixed `and`/`or` chains are still counted.
```gosu
// Compliant - every operand is already a named flag
if (isActive and hasQuota and not isLocked and isOwned and isVerified) { ... }
```

Example violation (6 operators):
```gosu
if ((x and y) or (a == b) and (c == d) or (e != f) and (g == (h or i))) { ... }
```

Recommended fix - extract named booleans:
```gosu
var isXY  = x and y
var isABC = a == b and c == d
var isDEF = e != f and g == (h or i)
if (isXY or isABC or isDEF) { ... }
```

</details>
<details>
<summary>constant-branch examples</summary>

Flags if/else, ternary, and switch statements whose condition references a
configured constant name. This is a discovery tool - it answers
"what parts of the codebase branch on specific constant values?"

Requires configuration: `--rule-config constant-branch:constants=INMEMORY,STAGING,MOCK_MODE`

Matches configured names appearing as:

  - Field/constant access: `Constants.INMEMORY`, `Environment.MOCK_MODE`
  - Bare identifiers: `INMEMORY`
  - String literals (case-insensitive): `"INMEMORY"`, `"inMemory"`

```gosu
// Noncompliant (with constants=INMEMORY,STAGING)
if (env == Constants.INMEMORY) { ... }
var x = (mode == "STAGING") ? stageUrl : prodUrl
switch (env) { case Constants.INMEMORY: ... }

// Compliant
if (env == Constants.PRODUCTION) { ... }
if (x > 0) { ... }
```

</details>
<details>
<summary>duplicate-branch-code examples</summary>

Detects if/else branches that contain identical or near-identical code blocks -
a sign that duplicated logic should be extracted or conditions merged.

```gosu
// Noncompliant - branches have identical code
if (isReady) {
  var result = service.calculate(input)
  logger.info("Calculated: " + result)
  dao.save(result)
  notifyListeners(result)
  audit.log("calculation", result)
  return result
} else {
  var result = service.calculate(input)
  logger.info("Calculated: " + result)
  dao.save(result)
  notifyListeners(result)
  audit.log("calculation", result)
  return result
}

// Compliant - branches have distinct logic
if (isReady) {
  return service.calculate(input)
} else {
  return fallback.getDefault()
}
```

Variable names are ignored when comparing. Branches that differ only in string or numeric
constants are reported as such, not as identical, and not at all with `exactOnly`.

 Config: `minTokens` (default 24; shorter
branches are skipped), `similarityThreshold` (default 0.85) and `exactOnly`
(default `false`).

</details>
<details>
<summary>duplicate-condition examples</summary>

Detects `if / else if` chains where a condition expression is repeated -
making the duplicate branch unreachable (or at best misleading).

### Flagged example
```gosu
if (param == 1)
  openWindow()
else if (param == 2)
  closeWindow()
else if (param == 1)   // Noncompliant - same condition as the first branch
  moveWindowToTheBackground()
```

### Not flagged
```gosu
if (param == 1)
  openWindow()
else if (param == 2)
  closeWindow()
else if (param == 3)
  moveWindow()
```

A repeated condition is only called unreachable when it provably reads the same values the
second time: every operand is a literal, a local, a parameter or a plain field of the class.
A condition with a method call (getter-style calls included), a property read or a member
access on another object, or a local that a lambda assigns, can give a different answer on the
second evaluation (`it.next() == 1` twice), so it is not reported. A field operand also
needs every earlier condition of the chain to be free of calls, since a call could change it.
A comparison or arithmetic operator (such as `==`) also needs both operands to be built-in
values (a primitive, boxed number, String, enum or literal): on any other object it runs the
object's own `equals` or `compareTo`, which could give a different answer the second
time, so a repeated `a == b` over domain objects, or over a type that did not resolve, is not reported.

The rule also reports an operand that appears in two compound (`and`/`or`)
conditions of one chain, such as `a` in `if (a and b) ... else if (a and c)`.

A duplicate `else if` branch is also structurally unreachable - JaCoCo will always
report it as a missed branch (0% branch coverage).

</details>
<details>
<summary>empty-control-body examples</summary>

Flags an `if`, `else`, `while`, `do-while` or `for` whose body has no
statements, including the stray semicolon in `if (x);`.

```gosu
// Noncompliant
if (isReady) { }
if (isReady);                    // stray semicolon: the next line always runs
doWork()
if (isReady) { doWork() } else { }
while (running);
for (item in items) { }

// Compliant
if (isReady) { doWork() }
while (queue.poll() != null) { } // drains the queue: the condition does the work
if (isReady) {
  // intentionally empty - vaccine reminders come later    (only with allowCommentedBody=true)
}
```

A braced empty loop is left alone when its condition or iterable calls something
(`while (queue.poll() != null) { }`); a property read does not count. A bare `;` body is
always flagged.

**Configuration** (as for `empty-catch`); only comments inside the braces count:

  - `allowCommentedBody=true` - a body holding only comments is not flagged. Default
      `false`.
  - `allowedCommentPatterns=intentional,expected` - allow only comments containing one of
      these substrings (case-insensitive); `allowCommentedBody` is then ignored.

**Not flagged:** empty functions, constructors, lambdas, `switch` cases, `try` and
`using`, and a body holding only a variable declaration.

</details>
<details>
<summary>loop-runs-once examples</summary>

Flags a loop whose body always ends in `return`, `break` or `throw` on its
first pass, so it can never run a second time.

```gosu
// Noncompliant: the loop body always returns on the first element
for (x in items) {
  return x
}

// Noncompliant: the while body always breaks
while (true) {
  work()
  break
}

// Compliant: the return is conditional, so the loop can continue
for (x in items) {
  if (x > 1) {
    return x
  }
}
```

Either the loop should be an `if`, or the condition that lets it continue is missing.
`for (x in c) { return x }` is also the "first element" idiom; use `first()` or
`firstWhere(...)` for it.

Not flagged: a loop with any `continue` aimed at it, an exit that is conditional (an
`if` without an `else`, a `catch` that falls through, a `switch` without
a `default`), a `break` that only ends an inner `switch`, a `return`
inside a lambda, an inner loop that may run zero times, `do { ... } while (false)` (a
deliberate run-once idiom), and an empty body.

</details>
<details>
<summary>missing-braces examples</summary>

Flags `if` and `else` branches that omit curly braces.

Brace-free single-statement branches are a common source of bugs - the
classic example being Apple's "goto fail" SSL vulnerability, where an
unbraced `if` caused security logic to be silently skipped:

```gosu
if (condition)
    doA()
    doB()     // always runs, even when condition is false
```

Both `if` bodies and `else` bodies are checked. `else if`
chains are handled naturally - each `if` in the chain is checked
independently.

Configuration (both keys are optional; the defaults flag every brace-free body):

  - `allowSingleLine` (default `false`) - when `true`, a brace-free body that
      starts and ends on one source line is allowed. For an `if` that is the line holding
      the closing parenthesis of the condition; for an `else` it is the line holding the
      `else` keyword. A body that runs over several lines is still flagged, and so is a
      one-liner whose body sits on the line below the condition or keyword.
  - `maxLength` (default `0`, meaning no limit) - only used together with
      `allowSingleLine`. A one-liner is allowed only if its whole source line, including
      indentation and any code beside the body (such as a closing brace before `else`), is at most this many
      characters; longer ones are reported with the line length. A negative or non-numeric
      value is treated as no limit.

Example: `--rule-config missing-braces:allowSingleLine=true,maxLength=80`

```gosu
// Noncompliant (default config)
if (user == null) return

// Compliant with allowSingleLine=true
if (user == null) return

// Still noncompliant with allowSingleLine=true: the body is on the next line
if (user == null)
    return
```

</details>
<details>
<summary>prefer-safe-navigation examples</summary>

Flags `&&` chains that null-check a variable and then use it, where Gosu's `?.`
operator does the same.

```gosu
// Noncompliant
if (product != null && product.getPrice() != null && product.getPrice().Amount > 0)

// Compliant
if (product?.Price?.Amount > 0)

// Compliant - the ?. rewrite would be true when foo is null
if (foo != null && not foo.isNull())
if (foo != null && foo.Name != "x")
if (foo != null && foo.length() < 5)
```

Only equivalent rewrites are suggested: a boolean call (`foo.isActive()`),
`foo.x != null`, and, for a non-primitive member, a relational compare or `==` with a
literal or primitive value. `foo.x == other` is not flagged when `other` could be null.
A relational or `==` compare on a primitive member is never flagged, because `?.` turns
it into `0` or `false`, not null.

Also not flagged: a bare property of the same class (`Value != null && Value.length() > 0`,
where each read runs the getter), and a chain where something that can run code sits between the
check and the use, such as `pet != null && recordAttempt() && pet.Name == "x"`.

</details>
<details>
<summary>redundant-condition examples</summary>

Flags `if` conditions that always have the same value, or boolean comparisons that can be
simplified.

```gosu
// Noncompliant
if (true) { doWork() }
if (1 == 1) { doWork() }
if (count == count) { doWork() }   // count is an int
if (flag == true) { doWork() }     // use: if (flag)
if (flag != false) { doWork() }    // flag : boolean

// Compliant
if (count > 0) { doWork() }
if (ratio == ratio) { doWork() }   // double: false for NaN
if (DEBUG) { doWork() }            // named constant (feature flag)
```

For a boxed `Boolean`, `flag != false` and `flag == false` are not flagged,
because the simpler form treats null differently.

Configuration:

  - `--rule-config redundant-condition:allowExplicitFalseComparison=true` - allow
      `flag == false` and `flag != true`
  - `--rule-config redundant-condition:flagNamedConstants=true` - also flag
      `if (DEBUG)`

</details>
<details>
<summary>single-case-switch examples</summary>

Detects `switch` statements that contain only a single `case` clause.

A switch with one case (with or without a `default`) is equivalent to a simple
`if` / `if-else` statement and should be rewritten as such. The switch
construct adds syntactic overhead without the clarity benefit it provides when there are
multiple branches.

### Flagged
```gosu
switch (code) {         // VIOLATION: only one case
  case 1:
    doSomething()
}

switch (status) {       // VIOLATION: one case + default ≡ if/else
  case "ACTIVE":
    activate()
  default:
    deactivate()
}
```

### Not flagged
```gosu
switch (code) {         // OK: two or more cases
  case 1: doA()
  case 2: doB()
  default: doC()
}

switch (code) {         // OK: default-only switch (no case clauses at all)
  default: doSomething()
}
```

</details>
<details>
<summary>switch-case-fallthrough examples</summary>

Flags a `switch` case that runs on into the next case.

In Gosu, like Java, a case does not stop at the next `case` label. Unless something
ends it, execution carries on into the following case's statements. That is occasionally
intended, but far more often it is a forgotten `break` that makes two cases both run.

A case is fine when its last statement always ends it: `break`, `return`,
`throw`, `continue`, or an `if`/`else` where every branch does one of
those. A `break` that only happens sometimes (inside an `if` with no `else`)
does not count. Several labels sharing one body (`case 1: case 2: ...`) are not
fall-through. The final clause of the switch is never flagged; a last `case` that runs on
into `default` is.

Mirrors the Gosu compiler warning `MSG_NONTERMINAL_CASE_CLAUSE`, which is normally
only visible in an IDE.

```gosu
// Noncompliant
switch (n) {
  case 1:
    print("one")          // falls into case 2
  case 2:
    print("two")
    break
}

// Compliant
switch (n) {
  case 1:
    print("one")
    break
  case 2:
    print("two")
    break
}
```

</details>
<details>
<summary>switch-default examples</summary>

Ensures every `switch` statement:

  - Has a `default` clause.
  - The `default` clause is the last case in the switch.

### Configuration

  - `allowCoveredEnumSwitch` (boolean, default `false`) - when `true`, a switch
      over an enum that names every constant is not reported for the missing `default`; a
      switch that misses a constant still is, and `switch-exhaustiveness-check` reports it
      too.

### Flagged
```gosu
// No default: an unexpected value silently does nothing
switch (status) {
  case "NEW":
    start()
    break
  case "DONE":
    finish()
    break
}

// default is not the last clause (Gosu also rejects this when compiling)
switch (status) {
  case "NEW":
    start()
    break
  default:
    ignore()
    break
  case "DONE":
    finish()
    break
}
```

### Not flagged
```gosu
switch (status) {
  case "NEW":
    start()
    break
  case "DONE":
    finish()
    break
  default:
    throw new IllegalStateException("Unexpected status: " + status)
}
```

</details>
<details>
<summary>switch-exhaustiveness-check examples</summary>

Flags a `switch` statement over an enum-typed expression that covers neither every enum
constant nor supplies a `default` clause.

A switch that falls through both of those safety nets silently does nothing when a new enum
constant is added later - the compiler gives no warning, and the missing branch only shows up
as a bug report once someone hits it at runtime. Requiring either full coverage or an explicit
`default` makes that gap visible at review time instead.

A switch that already has a `default` clause is out of scope for this rule - handling
unmatched values explicitly is exactly what `default` is for, and duplicating that check
here would just repeat the `switch-default` rule's job.

```gosu
enum Status { ACTIVE, PAUSED, CLOSED }

// Noncompliant - CLOSED is never handled, and there is no default to catch it
switch (status) {
  case ACTIVE:
    doActive()
  case PAUSED:
    doPaused()
}

// Compliant - every constant is covered
switch (status) {
  case ACTIVE:
    doActive()
  case PAUSED:
    doPaused()
  case CLOSED:
    doClosed()
}

// Compliant - a default clause explicitly handles anything not listed
switch (status) {
  case ACTIVE:
    doActive()
  default:
    doOther()
}
```

</details>
<details>
<summary>too-many-comparisons examples</summary>

Flags boolean-producing expressions with too many comparison operators
(`==`, `!=`, `<`, `<=`, `>`, `>=`).

Sibling to `complex-boolean`, which counts logical combinators
(`and`/`or`). This rule counts the comparisons themselves -
i.e. how many distinct equality/relational tests a single condition
performs. When a condition tests the same variable against N different
values, that's a "switch-disguised-as-if" smell better expressed as
a collection's `contains()`, a `switch`, or a lookup table.

Each comparison contributes 1 to the count regardless of how the
sub-results are combined. 3 is the default
threshold; override it with
`--rule-config too-many-comparisons:maxComparisons=N`.

Comparisons inside lambda bodies do NOT count toward the enclosing
condition - a lambda is a self-contained scope, and its own conditions are
checked independently if they appear in an `if`/`while`/etc.

Checked statement types: `if` / `else if`, `while`, `do-while`,
`switch` (discriminant), `return`, local `var` initializers, and
assignment statements.

```gosu
// Noncompliant (4 comparisons in one condition)
if (code == 200 or code == 201 or code == 204 or code == 304) { ... }

// Compliant
if ({200, 201, 204, 304}.contains(code)) { ... }
```

Configuration: `maxComparisons` (default 3) and `ignoreNullChecks` (boolean, default
`false`). With `ignoreNullChecks=true` a comparison against `null` is not counted, and
the count in the message and in the metric leaves it out too.

</details>
<details>
<summary>too-many-returns details</summary>

Flags functions that contain more than 5 return
statements.

Multiple return points make control flow harder to follow and complicate
reasoning about invariants, resource cleanup, and post-conditions. The
recommended fix is to restructure the function using guard clauses or to
extract sub-functions - keeping each function to a single logical exit point
wherever practical.

Configuration: `--rule-config too-many-returns:maxReturns=3`

</details>
<details>
<summary>while-literal-condition examples</summary>

Detects `while(true)` (an infinite loop) and `while(false)` (dead code, the body
never runs) loop conditions.

### Flagged
```gosu
while (true) {          // VIOLATION: literal infinite loop
  doWork()
  if (done) break
}

while (false) {         // VIOLATION: dead code - body never runs
  neverExecuted()
}
```

### Not flagged
```gosu
while (running) {       // OK: named boolean variable
  doWork()
}

while (!queue.empty()) { // OK: computed condition
  process(queue.poll())
}
```

</details>

### misuse

| Token | Detects |
|-------|---------|
| `bigdecimal-constant` | Flags new BigDecimal(0/1/10) and suggests BigDecimal.ZERO/ONE/TEN constants instead. |
| `bitshift` | Flags bitshift operators ('<<', '>>', '>>>') that are usually mistakes in business logic. |
| `bitwise-operator` | Flags bitwise operators ('&', '\|', '^') that may be confused with logical operators. |
| `concurrenthashmap-contains` | Flags unsafe use of '.contains()' instead of '.containsKey()' on ConcurrentHashMaps. |
| `consecutive-log-calls` | Flags runs of 2+ consecutive same-level log calls on the same logger that should be merged into one. |
| `date-time-format` | Flags incorrect date/time format patterns (e.g., 'mm' instead of 'MM' for months) in formatter calls and @JsonFormat. |
| `default-charset-reliance` | Flags String.getBytes(), new String(byte[]), readers/writers and other JDK APIs that silently use the platform default charset. |
| `deprecated-override` | Flags Gosu overrides of @Deprecated methods (Java, or Gosu with checkGosuDeprecated). |
| `deprecated-usage` | Flags calls to or reads of @Deprecated methods or fields, or construction of @Deprecated classes. |
| `duplicate-null-check` | Flags redundant null checks on the same variable in the same code path. |
| `dynamic-receiver` | Flags method calls, property accesses, and declarations whose type is dynamic.Dynamic, and by-name property access on a bean - they bypass type-based lint and taint analysis. *(disabled by default - activate with `--enable-rules dynamic-receiver`)* |
| `enhancement-chain-simplify` | Suggests firstWhere, countWhere or hasMatch for where(...).first(), where(...).Count and where(...).HasElements. *(disabled by default - activate with `--enable-rules enhancement-chain-simplify`)* |
| `equals-hashcode-contract` | Flags classes that override equals() without hashCode() (or vice versa), or overload equals with a non-Object parameter. |
| `equals-self-comparison` | Flags this == o inside equals(Object): in Gosu == calls equals(), so any other object recurses until the stack overflows. |
| `exception-as-string` | Flags explicit 'e as String' casts on Throwable subtypes - use getMessage() or pass the exception to the logger directly. |
| `expensive-construction-in-loop` | Flags SimpleDateFormat, MessageDigest, DocumentBuilderFactory and ObjectMapper instances created inside a loop. |
| `expired-suppression` | Flags @SuppressWarnings("gslint:...") annotations whose until date has passed; reports only with --suppression-config expired=report. |
| `explicit-gc` | Flags System.gc() and Runtime.getRuntime().gc() calls (the JVM should manage GC; explicit calls cause unpredictable pauses). |
| `file-write` | Flags filesystem write operations that may fail on environments with restricted file-write access. |
| `float-equality` | Flags == and != comparisons on float/double values; use an epsilon tolerance or BigDecimal instead. |
| `floating-future` | Flags a Future-returning call whose result is discarded as a bare statement. |
| `foreach-modify` | Flags collection mutations on the same collection being iterated in a foreach loop. |
| `format-arg-count` | Flags String.format() calls where placeholder count does not match argument count. |
| `frozen-log-level` | Flags static fields set from a logger level check (e.g. static var x = LOG.DebugEnabled), which freezes the log level. |
| `future-get` | Flags Future.get() calls with no timeout argument (blocks the thread indefinitely). |
| `hardcoded-ip-address` | Flags string literals containing a hardcoded IPv4 or IPv6 address; use configuration instead. |
| `hardcoded-line-separator` | Flags hardcoded "\n", "\r", or "\r\n" string literals; use System.lineSeparator() for portability. |
| `hardcoded-uuid` | Flags string literals matching UUID shapes (canonical 8-4-4-4-12 dashed form or 32-char compact hex). |
| `identity-compare-on-value` | Flags === and !== on String, boxed numerics, BigDecimal, or BigInteger; these compare by reference, not value. |
| `immutable-collection-null` | Flags null arguments passed to immutable collection factories ('List.of', 'Set.of', 'Map.of'). |
| `incompatible-equality` | Flags == or != between types the compiler rejects, such as String == Integer or int == null. *(disabled by default - activate with `--enable-rules incompatible-equality`)* |
| `indexed-removal` | Flags 'list.remove(i)' by index during for-each iteration (causes element skipping). |
| `inline-collection-call` | Flags method calls made directly on an inline collection or map literal ({'a','b'}.contains(...)), which allocates a throwaway object on every execution. |
| `integer-division-to-floating` | Flags var declarations of type double/float whose initializer divides two integral operands, silently truncating the result before it is widened. |
| `interval-boundary-confusion` | Flags inclusive (..) ranges with .size()/.length upper bound - likely needs exclusive (..\|). |
| `java-final-override` | Flags Gosu overrides of final Java methods. |
| `java-style-cast` | Flags a Java-style cast like (String) o; in Gosu the cast is 'o as String'. |
| `jdk-clock-read` | Flags 'new Date()', Calendar.getInstance(), java.time now(), JVM-backed Clock factories and System.currentTimeMillis() passed into a date, so JDK date construction is visible. Disabled by default. *(disabled by default - activate with `--enable-rules jdk-clock-read`)* |
| `jvm-global-default-mutation` | Flags Locale.setDefault, TimeZone.setDefault and Default assignments, which change a default every thread shares. |
| `lock-not-in-finally` | Flags lock() calls in a try body whose finally block is missing or lacks a matching unlock(); deadlock risk. |
| `log-entry-exit` | Flags trace/debug entry and exit log calls at function boundaries. |
| `malformed-string-interpolation` | Flags string interpolation with mismatched or incorrect syntax. |
| `malformed-suppression` | Flags @SuppressWarnings("gslint:...") annotations with invalid metadata, no rule name, or a value that cannot be evaluated. |
| `manual-stream-copy` | Flags loops containing both read() and write() calls; use a stream copy utility instead. |
| `map-returns-collection` | Flags 'map()' operations that return nested collections that could be flattened with 'flatMap()'. |
| `no-base-to-string` | Flags explicit .toString() calls, string interpolation, and string concatenation on a type that never overrides Object.toString(). |
| `null-to-empty-string` | Flags 'str != null ? str : ""' patterns; use 'str ?: ""' instead. |
| `precision-loss-narrowing-cast` | Flags narrowing casts and implicit coercions to int/Integer from wider types (long, float, double, BigInteger, BigDecimal) that silently lose precision. |
| `prefer-object-utils` | Flags null-check chains and null defaults that a single ObjectUtils call can replace. |
| `prefer-string-utils` | Flags hand-written empty, blank, default, trim and equalsIgnoreCase checks that a single StringUtils call can replace. |
| `process-spawn` | Flags Runtime.exec() and new ProcessBuilder(...) calls (OS process spawning is fragile and a source of command-injection vulnerabilities). |
| `pure-result-unused` | Flags a bare call to an immutable or pure method (s.trim(), date.plusDays(1), list.orderBy(...)) whose returned value is thrown away. |
| `redundant-size-check` | Flags redundant size comparisons that are always true or always false. |
| `reflection-use` | Flags Java reflection (java.lang.reflect, method handles) and Gosu TypeSystem.* calls that bypass compile-time type safety. |
| `regex-bad-pattern` | Flags regex patterns with ReDoS risk, invalid character ranges, or trivially broad wildcards. |
| `regex-compile-in-loop` | Flags Pattern.compile() and implicit regex compilation (matches/replaceAll/replaceFirst) inside loops. |
| `self-argument-call` | Flags a call that passes its own receiver as the argument, such as x.equals(x) or list.addAll(list). |
| `static-member-via-instance` | Flags a static property or field accessed through an object instead of its type. Disabled by default. *(disabled by default - activate with `--enable-rules static-member-via-instance`)* |
| `system-exit` | Flags 'System.exit()', 'Runtime.exit()' and 'Runtime.halt()' calls (usually a mistake in library code). |
| `system-property-env-scope` | Flags System.getProperty/getenv and Boolean.getBoolean-style property reads outside configured packages or classes. *(disabled by default - activate with `--enable-rules system-property-env-scope`)* |
| `thread-primitives` | Flags direct use of Thread, Runnable, ExecutorService and related threading primitives. Disabled by default: legitimate in framework code; enable for application-layer modules only. *(disabled by default - activate with `--enable-rules thread-primitives`)* |
| `thread-sleep` | Flags 'Thread.sleep()' and 'TimeUnit.sleep()' calls (usually a mistake; use events or futures instead). |
| `tomap-no-merge` | Flags 'toMap()' without a merge function on non-unique keys (throws exception at runtime). |
| `tostring-misuse` | Flags incorrect use of '.toString()' on arrays, streams, and optional objects. |
| `typeof-equality` | Flags 'typeof x == Foo', an exact-type test where 'x typeis Foo' (which also accepts subtypes) is usually meant. *(disabled by default - activate with `--enable-rules typeof-equality`)* |
| `unguarded-log-call` | Flags log.debug() and log.trace() calls not wrapped in isDebugEnabled()/isTraceEnabled() guards. |
| `unsafe-static-formatter` | Flags static SimpleDateFormat/DateFormat fields; these are thread-unsafe and should be instance-level or use java.time.format.DateTimeFormatter. *(disabled by default - activate with `--enable-rules unsafe-static-formatter`)* |

<details>
<summary>bigdecimal-constant examples</summary>

Detects `new BigDecimal(0)`, `new BigDecimal(1)`, and `new BigDecimal(10)`
(and their string-literal equivalents) and suggests the named constants instead.

`java.math.BigDecimal` ships with three named constants that are more readable,
allocation-free (implementations may cache them), and unambiguous about intent:
`BigDecimal.ZERO`, `BigDecimal.ONE`, and `BigDecimal.TEN`.

### Flagged → suggested replacement
```gosu
new BigDecimal(0)    →  BigDecimal.ZERO
new BigDecimal("0")  →  BigDecimal.ZERO
new BigDecimal(1)    →  BigDecimal.ONE
new BigDecimal("1")  →  BigDecimal.ONE
new BigDecimal(10)   →  BigDecimal.TEN
new BigDecimal("10") →  BigDecimal.TEN
```

### Not flagged
```gosu
new BigDecimal(42)        // no named constant for 42
new BigDecimal("3.14")    // no named constant for 3.14
new BigDecimal(someVar)   // not a literal
BigDecimal.ZERO           // already using the constant
```

</details>
<details>
<summary>bitshift details</summary>

Detects bitshift operations (`<<`, `>>`, `>>>`).
Bitshift operations can be error-prone and are often a sign of low-level bit manipulation
that may not be suitable for high-level business logic.

Configuration:

  - `allowHashCode` (boolean, default `false`) - when `true`, bitshift
      operations inside a `hashCode` function are not flagged. Bitshifts are occasionally
      used in manual `hashCode` implementations for fast multiplication alternatives.

</details>
<details>
<summary>bitwise-operator examples</summary>

Detects bitwise operators (`&`, `|`, `^`).

Bitwise operators on non-flag integer values are rare in high-level
business logic and are a common source of bugs - most often the developer
intended the short-circuit boolean operators (`&&` / `and`,
`||` / `or`) instead.

Common mistakes caught by this rule:
```gosu
if (a & b) { ... }     // likely meant a && b
if (x | y) { ... }     // likely meant x || y
var mask = flags ^ 0xFF // legitimate but worth flagging for review
```

Configuration:

  - `allowHashCode` (boolean, default `false`) - when `true`, bitwise
      operators inside a `hashCode` function are not flagged. Bitwise ops are idiomatic
      in manual `hashCode` implementations (e.g. `result = 31 * result ^ field`).

</details>
<details>
<summary>concurrenthashmap-contains examples</summary>

Detects ConcurrentHashMap.contains(key) and recommends containsKey(key) instead.

`ConcurrentHashMap.contains(x)` is a legacy `Hashtable` method that tests the
values, not the keys. Code that reads like a key lookup silently searches the wrong thing.

### Flagged
```gosu
var map : ConcurrentHashMap = new ConcurrentHashMap()
if (map.contains(key)) {      // looks like a key check, but searches values
  print("found")
}
```

### Not flagged
```gosu
if (map.containsKey(key)) {   // explicit key lookup
  print("found")
}

var list = new ArrayList()
if (list.contains(x)) {       // contains() is correct on a List
  print("found")
}

var plain : java.util.Map = new ConcurrentHashMap()
plain.contains(key)           // not valid Gosu (Map has no contains()); the receiver is typed Map, never matched
```

</details>
<details>
<summary>consecutive-log-calls examples</summary>

Detects consecutive log calls at the same level on the same logger that should be merged
into a single call.

Each log statement - even a simple string literal - independently triggers timestamp
capture, level-threshold evaluation, and log-record allocation. Two consecutive
`LOG.debug("Hello")` / `LOG.debug("World")` calls pay that overhead twice;
merging them into `LOG.debug("Hello World")` (or a multi-line format string) halves it.

All six standard log levels are covered: `trace`, `debug`, `info`,
`warn`, `error`, and `fatal`.

A "run" is broken by any of:

  - A different log level (e.g. `debug` followed by `info`)
  - A different logger variable (e.g. `LOG.debug` followed by `AUDIT_LOG.debug`)
  - Any non-log statement between the calls

### Flagged
```gosu
LOG.debug("Hello")   // VIOLATION: start of a 2-call run
LOG.debug("World")
```

### Not flagged
```gosu
// Single call (no run)
LOG.debug("only one")

// Level change breaks run
LOG.debug("step")
LOG.info("done")

// Different logger breaks run
LOG1.debug("a")
LOG2.debug("b")

// Non-log statement breaks run
LOG.debug("before")
doSomething()
LOG.debug("after")
```

</details>
<details>
<summary>date-time-format examples</summary>

Detects common date/time format pattern mistakes wherever a pattern is written: `SimpleDateFormat`,
`DateTimeFormatter.ofPattern`, Apache Commons Lang `FastDateFormat.getInstance` and
`DateFormatUtils.format` / `formatUTC`, Gosu's `Date.toStringWithFormat`, and Jackson's
`@JsonFormat(:pattern = ...)`. Each finding names where the pattern was written
(`FastDateFormat pattern issue: ...`).

Flags patterns that contain case-sensitive pattern letters used incorrectly:

  - **mm vs MM**: `mm` is minutes, `MM` is months; reported in a pattern with no hour
      letter, or when `mm` stands between year and day letters (`yyyy-mm-dd HH:mm`)
  - **hh vs HH**: `hh` is 12-hour, `HH` is 24-hour format
  - **YYYY vs yyyy**: `YYYY` is week-based year, `yyyy` is calendar year
  - **D vs dd**: `D` is day of year (1-366), `dd` is day of month (1-31); only
      reported in a pattern that also has a month letter, so the ordinal date
      `yyyy-DDD` is left alone

Quoted text (`'at'`, `'HH'`) is never a pattern letter: it neither triggers a finding
nor excuses one. `YYYY` next to a week-of-year letter (`YYYY-'W'ww`) is the correct
ISO week-date pairing and is not reported.

The pattern may be a literal, a local variable assigned a literal once, or a Gosu constant: one in
this class or another, one built by concatenation, or one defined as another constant. A Java constant,
a non-final field, a parameter and a method call are not followed. When a class has compile errors (for
example a missing type), only its own constants written as a plain literal are still followed; its
constants are not followed from other classes, and its computed ones (concatenation, alias) not at all.

`@JsonFormat` is checked on a class, field, property, method or parameter (constructor ones too), only
when the annotated type is a `java.util.Date`, `Calendar` or `java.time` type and the
pattern is written as `:pattern = ...`. On any other type it is left alone, because Jackson can
format other libraries' date types with their own letters (Joda-Time's `Y` is year of era).

The Commons Lang and Jackson call sites are only recognized when commons-lang3 or
jackson-annotations is on the class path; without the jar they are silent. `Date.toStringWithFormat`
ships with Gosu and needs nothing. Not checked: `DateUtils.parseDate`,
`DurationFormatUtils`, Spring's `@DateTimeFormat`, and formatter objects passed around after
they were built. Suppress with `@SuppressWarnings("gslint:date-time-format")` on the function,
field or class, including the member that carries the `@JsonFormat`.

### Flagged
```gosu
new SimpleDateFormat("yyyy-mm-dd")               // mm is minutes, not months
new SimpleDateFormat("hh:mm:ss")                 // hh is 12-hour, likely wanted HH
DateTimeFormatter.ofPattern("YYYY-MM-dd")        // YYYY is week-based year
FastDateFormat.getInstance("yyyy-mm-dd")         // mm is minutes
DateFormatUtils.format(birthDate, "YYYY-MM-dd")  // YYYY is week-based year
birthDate.toStringWithFormat("yyyy-mm-dd")       // mm is minutes

@JsonFormat(:pattern = "yyyy-mm-dd")             // mm is minutes
var _birthDate : Date
```

### Not flagged
```gosu
new SimpleDateFormat("yyyy-MM-dd")               // correct month pattern
new SimpleDateFormat("HH:mm:ss")                 // correct 24-hour format
new SimpleDateFormat("hh:mm:ss a")               // correct 12-hour with AM/PM

@JsonFormat(:pattern = "yyyy-MM-dd'T'HH:mm:ss")
var _adoptedOn : Date
```

</details>
<details>
<summary>default-charset-reliance examples</summary>

Flags JDK calls and constructors that silently use the platform's default charset to
convert between bytes and characters.

On Java 11 and 17 the default charset depends on the operating system and locale - it is
usually `windows-1252` on a Windows laptop and `UTF-8` on a Linux server. The
same `"café".getBytes()` therefore produces different bytes on a developer's machine
and in production, and text with accents or non-Latin characters gets corrupted in files,
hashes, and network payloads. (UTF-8 only became the default everywhere in JDK 18.)
Passing an explicit `Charset` makes the behavior the same on every machine.

Flagged APIs (only the overloads that take no charset):

  - `String.getBytes()`, `new String(byte[])`, `new String(byte[], int, int)`
  - `ByteArrayOutputStream.toString()`
  - `new InputStreamReader(InputStream)`, `new OutputStreamWriter(OutputStream)`
  - `new FileReader(...)`, `new FileWriter(...)`
  - `new PrintWriter(String|File|OutputStream)`, `new PrintStream(String|File|OutputStream)`
  - `new Scanner(InputStream|File|Path)`

Not flagged: `new String(char[])` (no bytes are decoded), Gosu's
`File.read()` / `File.write()` enhancements and `java.nio.file.Files`
helpers (both always use UTF-8), constructors of subclasses of the listed types, and a
`toString()` that a `ByteArrayOutputStream` subclass overrides. A subclass that
only inherits `toString()` is still flagged, since the default-charset code is what runs.

```gosu
// Noncompliant
var bytes = text.getBytes()
var text2 = new String(bytes)
var reader = new InputStreamReader(stream)

// Compliant
var bytes = text.getBytes(StandardCharsets.UTF_8)
var text2 = new String(bytes, StandardCharsets.UTF_8)
var reader = new InputStreamReader(stream, StandardCharsets.UTF_8)
```

</details>
<details>
<summary>deprecated-override examples</summary>

Flags Gosu methods and property accessors that override a `@Deprecated` Java method, whether
the Java class is the direct superclass or further up. Methods of implemented interfaces are not
checked.

Overriding a deprecated method couples the Gosu class to a legacy Java API at the
inheritance level - a stronger coupling than simply calling the method. Consider whether
the base class offers a non-deprecated replacement, or whether the Gosu class should use
composition instead of inheritance.

By default, only overrides of Java-declared `@Deprecated` methods are flagged - a
Gosu method annotated `@Deprecated` on a Gosu supertype is not (Gosu-to-Gosu deprecation
is a different concern). Set `checkGosuDeprecated=true` via `--rule-config` to also
flag overrides of Gosu-declared `@Deprecated` methods.

```gosu
// Noncompliant - Component.show() is deprecated
class PetPanel extends java.awt.Component {
  override function show() { }
}

// Compliant - paint() is not deprecated
class PetPanel extends java.awt.Component {
  override function paint(g : java.awt.Graphics) { }
}
```

</details>
<details>
<summary>deprecated-usage examples</summary>

Flags calls to or reads of a `@Deprecated` method or field, on any receiver - including
one declared on an interface rather than a class - as well as constructing an instance of a
`@Deprecated` class. A property read counts as a use of its getter (`date.Year`), and
inherited members used without a receiver are included. Property writes,
including `+=`, are not checked.

`deprecated-override` only catches overriding a deprecated method; this rule
catches the more common case of simply using one, e.g. `someList.method()` where
`method` is declared `@Deprecated` on the `List` interface itself, not just
on a concrete implementation.

By default, only Java-declared `@Deprecated` methods, fields, and classes are
flagged - a Gosu method, property, or class annotated `@Deprecated` is not (Gosu-to-Gosu
deprecation is a different concern). Set `checkGosuDeprecated=true` via
`--rule-config` to also flag calls to / reads of / construction of Gosu-declared
`@Deprecated` members and classes.

```gosu
// Noncompliant - Thread.stop() is deprecated
function stopIt(t : Thread) {
  t.stop()
}

// Noncompliant - java.applet.Applet is @Deprecated at the class level
function makeApplet() {
  var a = new java.applet.Applet()
}

// Compliant - join() is not deprecated
function joinIt(t : Thread) {
  t.join()
}
```

</details>
<details>
<summary>duplicate-null-check examples</summary>

Flags a variable that is checked for null more than once in the same function body
without an intervening reassignment.

Repeated identical null checks on the same variable are almost always either a
copy-paste error (the developer meant to check a different variable) or dead code
(the second check can never have a different result).

A `== null` and a `!= null` check on the same variable are treated as
different operators and are not flagged - that pattern is a valid guard-then-assert idiom.
A null check that follows a reassignment of the variable is also not flagged. Only locals and
parameters are tracked; fields are not, because a call in between can change them (the inner
check of double-checked locking is deliberate).

```gosu
// Noncompliant - item is checked twice without reassignment
function process(item : MyItem) {
  if (item == null) { return }
  doWork(item)
  if (item == null) { return }  // duplicate; item cannot have changed
}

// Compliant - only one null check
function process(item : MyItem) {
  if (item == null) { return }
  doWork(item)
}

// Compliant - reassignment resets tracking
function process(item : MyItem) {
  if (item == null) { return }
  item = fallback()
  if (item == null) { return }  // OK; checking the new value
}
```

Not reported: checks in different arms of one `if`/`else`, variables that a lambda
assigns, and a guard repeated in `and`/`or`
conditions of one `if`/`else if` chain.

</details>
<details>
<summary>dynamic-receiver examples</summary>

Flags method calls, property accesses, and variable declarations whose type resolves
to `dynamic.Dynamic`. In security-sensitive codebases, dynamic receivers can
silently bypass type-based lint rules (taint analysis, forbidden-class checks) because
the receiver's real class is not known.

These are flagged independently:

  - Function and constructor parameters declared as `dynamic.Dynamic`, and function and
      property getter return types, also on interface and abstract methods
  - Class-level fields declared as `dynamic.Dynamic`
  - Local variables (including those inside constructor bodies) declared as `dynamic.Dynamic`
  - Method calls whose receiver resolves to `dynamic.Dynamic`
  - Property/field accesses whose receiver resolves to `dynamic.Dynamic`
  - A `dynamic.Dynamic`-typed value assigned into a variable, local, or field declared
      with a concrete (non-dynamic, non-`Object`) type - a var initializer, a plain
      reassignment, or a member/field assignment
  - Explicit casts: `x as dynamic.Dynamic`
  - Associative property access on a bean, read or written: `pet["Name"]`. The property is
      looked up by name at run time, so the compiler cannot check it. Indexing a map, a list, an
      array or a `dynamic.Dynamic` value is not flagged, nor is a receiver that may only
      look like a bean because a type does not resolve.

```gosu
// Noncompliant
var obj : dynamic.Dynamic = new Dynamic()
obj.exec(cmd)

// Noncompliant - unsafe assignment: dynamic value flows into a concretely-typed local
var result : String = obj.exec(cmd)

// Noncompliant - the property name is only checked at run time
var month = birthDate["month"]

// Compliant
var sameMonth = birthDate.Month
var proc : Runtime = Runtime.getRuntime()
proc.exec(cmd)

// Not an unsafe assignment: Object is an intentional widening (the exec call is still reported)
var anyResult : Object = obj.exec(cmd)
```

Token: `dynamic-receiver` (off by default; opt-in via `--enable-rules dynamic-receiver`).

</details>
<details>
<summary>enhancement-chain-simplify examples</summary>

Suggests the single Gosu enhancement call for a two-call chain.

```gosu
// Noncompliant
var first = items.where(\ i -> i.Active).first()
var n = items.where(\ i -> i.Active).Count
var any = items.where(\ i -> i.Active).HasElements

// Compliant
var first = items.firstWhere(\ i -> i.Active)
var n = items.countWhere(\ i -> i.Active)
var any = items.hasMatch(\ i -> i.Active)
```

The single call states the intent and stops at the first match instead of building a
filtered result. Both forms of each pair give the same result for empty
collections, null elements and a null receiver, with one deliberate difference: `where`
runs the condition on every element, while `firstWhere` and `hasMatch` stop at the
first match. A condition that throws for a later element, or has side effects, therefore behaves
differently: for a list holding `"match"` and `null`, the condition
`s.length() > 0` makes the chain throw while `firstWhere` returns `"match"`.
`countWhere` visits every element like `where` does, so `Count` has no such
difference.

This rule is off by default. Turn it on with `--enable-rules enhancement-chain-simplify`.

Both calls must resolve to the Gosu enhancement (list, collection, iterable or array). Not
flagged: a chain broken by a variable (`var w = xs.where(c); w.first()`), extra arguments
(`first(n)`), a longer chain (`where(c).map(f).first()`), a null-safe call
(`?.`), a type that declares its own `where` or `first`, a type whose
`firstWhere`, `countWhere` or `hasMatch` is not the Gosu enhancement (the
suggestion would call different code), and a receiver whose type does not resolve. `orderBy(k).first()` is deliberately not suggested as
`minBy(k)`: with a null element or key the chain throws and `minBy` does not.

</details>
<details>
<summary>equals-hashcode-contract examples</summary>

Flags a class that overrides only one of `equals()` and `hashCode()`, or that overloads
`equals()` with a non-`Object` parameter. Gosu's `==` calls `equals()`, so
two objects can compare equal yet be distinct keys in a `HashMap` or `HashSet`.

Configuration:

  - `checkHashCodeWithoutEquals` (default `true`) - flag `hashCode()` alone
  - `checkCovariantEquals` (default `true`) - flag the non-`Object` overload

```gosu
// Noncompliant - no hashCode()
class Widget {
  var _id : int
  override function equals(o : Object) : boolean {
    return o typeis Widget && o._id == _id
  }
}

// Noncompliant - overload; HashMap never calls it
class Money {
  var _cents : int
  function equals(o : Money) : boolean {
    return o._cents == _cents
  }
}
```

</details>
<details>
<summary>equals-self-comparison examples</summary>

Flags `this == other` (or `other == this`) inside `equals(Object)`.

In Gosu the `==` operator calls `equals()` (after a quick check that both sides
are not the very same object, and that neither is `null`). Inside `equals(Object)`
itself, comparing `this` with the parameter using `==` therefore works when the
argument is the same object, but for any other non-null argument it calls `equals()` again
with the same arguments, which runs the same comparison, and so on until the stack overflows. So
the bug hides until the first time two different objects are compared. In Java the same line is a
harmless shortcut, which is why it is easy to carry over by habit. Use `===` to compare
identity (the same object).

Both operand orders are flagged, and so is `!=`. Comparing the parameter with
something other than `this` (for example a field of a local copy), a different method
named `equals` (another parameter type, or a static two-argument helper), and `===`
are all fine.

Mirrors the Gosu compiler warning `MSG_WARN_ON_SUSPICIOUS_THIS_COMPARISON`, which is
normally only visible in an IDE. The rule additionally checks that the method really is an
instance `equals(Object)` and that the operands are `this` and that method's own
parameter.

```gosu
// Noncompliant
override function equals(o : Object) : boolean {
  if (this == o) {            // for a different object, calls equals() again - infinite recursion
    return true
  }
  ...
}

// Compliant
override function equals(o : Object) : boolean {
  if (this === o) {           // identity comparison
    return true
  }
  ...
}
```

</details>
<details>
<summary>exception-as-string examples</summary>

Detects explicit casts of Exception/Throwable subtypes to String via the `as` operator.

`e as String` coerces the exception via Gosu's coercion machinery, producing
a string like `"java.lang.RuntimeException: message"`. This is rarely the intent -
developers usually want `e.getMessage()` for just the message, or to pass `e`
directly to the logger so the full stack trace is preserved.

```gosu
// Noncompliant
catch (e : Exception) {
  var msg = e as String
  logger.error(msg)
}

// Compliant
catch (e : Exception) {
  logger.error("operation failed", e)
}
```

</details>
<details>
<summary>expensive-construction-in-loop examples</summary>

Flags construction of a known expensive object on every iteration of a for-each, `while` or
`do-while` loop. This is performance advice, reported at low severity.

Built-in types: `SimpleDateFormat`, `MessageDigest.getInstance(...)` and
`DocumentBuilderFactory.newInstance()` (not thread-safe: move to a local before the loop), and
Jackson's `ObjectMapper` (thread-safe: a local or static field). `Pattern.compile()` is
covered by `regex-compile-in-loop`. Code in a closure written inside a loop is not reported.

Configuration:

  - `extraTypes` - additional types (comma-separated names); matches `new T(...)` and
      static factories on `T` that return a `T`
  - `disableDefaults=true` - use only `extraTypes`

```gosu
// Noncompliant
for (order in orders) {
  var fmt = new SimpleDateFormat("yyyy-MM-dd")
  print(fmt.format(order.Date))
}

// Compliant
var fmt = new SimpleDateFormat("yyyy-MM-dd")
for (order in orders) {
  print(fmt.format(order.Date))
}
```

</details>
<details>
<summary>expired-suppression examples</summary>

Flags `@SuppressWarnings("gslint:...")` annotations whose `until` date has passed, when the
run uses `--suppression-config expired=report`. Values for other tools, such as
`"unchecked"`, are ignored. Without that setting the rule reports nothing: by default
an expired suppression simply stops working, and the finding it hid is reported again.

Use the setting when a passed date must not bring findings back, for example shortly before a
release. The suppressions keep working, and this rule lists the ones to clean up, including those that
no longer hide anything. A run limited with `--rules` must list this rule too; without it such a
run only logs a warning.

A suppression is still valid on the `until` date itself. Today is the machine's local date,
unless `asOf=yyyy-MM-dd` is set. The findings do not change the exit code by themselves.

```gosu
// Noncompliant from 2027-03-02 on
@SuppressWarnings("gslint:empty-catch;until=2027-03-01")

// Compliant: fixed and removed, or given a new date
@SuppressWarnings("gslint:empty-catch;until=2027-09-01")
```

</details>
<details>
<summary>explicit-gc examples</summary>

Detects explicit garbage collection calls: `System.gc()` and
`Runtime.getRuntime().gc()`.

Explicit GC calls are at best a hint the JVM is free to ignore, and at worst trigger a
full stop-the-world GC pause in production at an uncontrolled moment, hurting latency and
throughput. Rely on the JVM's own GC heuristics instead.

### Flagged
```gosu
System.gc()                    // VIOLATION
Runtime.getRuntime().gc()      // VIOLATION
var rt = Runtime.getRuntime()
rt.gc()                        // VIOLATION
```

### Not flagged
```gosu
myObject.gc()   // custom method named gc() on a non-Runtime type
```

</details>
<details>
<summary>file-write examples</summary>

Flags filesystem write operations that may fail on environments with restricted file access.

Some deployment environments (cloud tenants, sandboxed containers, read-only runtimes)
prohibit all filesystem writes, including writes to `/tmp`. Code that constructs a
`FileWriter` or calls `Files.write()` compiles and passes tests on a developer
workstation but fails at runtime with an `AccessControlException` or OS-level denial
on a restricted host.

The rule flags four groups of write entry points:

  - JDK constructors: `FileWriter`, `FileOutputStream`,
      `RandomAccessFile` (not when its mode is the literal `"r"`), and
      `java.util.Formatter` when its first argument is a file name or `File`
      (`new Formatter()`, `new Formatter(new StringBuilder())` and
      `new Formatter(System.out)` write no file and are not flagged)
  - Gosu `Map` enhancement: `writeToPropertiesFile(File)` on any
      `java.util.Map`
  - JDK NIO / Guava `Files`: `write`, `writeString`,
      `newBufferedWriter`, `newOutputStream`, `createTempFile`,
      `copy`, `move`, `append`, `asByteSink`, `asCharSink`,
      `touch`, `createTempDir`; Guava `MoreFiles` is checked too, and
      `Files.copy(Path, OutputStream)` is not flagged
  - Apache Commons IO `FileUtils`: `writeStringToFile`,
      `writeByteArrayToFile`, `writeLines`, `write`, `touch`,
      `copyFile`, `copyDirectory`, `copyToDirectory`,
      `copyURLToFile`, `moveFile`, `moveDirectory`,
      `moveToDirectory`, `forceMkdir`, `forceMkdirParent`

```gosu
// Noncompliant
function persist(data : String) {
  new FileWriter("/tmp/cache.txt").write(data)
  Files.writeString(Paths.get("/var/log/app.log"), data)
  FileUtils.writeStringToFile(new File("/tmp/out.txt"), data)
}

// Compliant - delegate to an injected storage abstraction
function persist(data : String) {
  _storageService.write("cache", data)
}
```

</details>
<details>
<summary>float-equality examples</summary>

Flags `==` and `!=` comparisons where either operand is a `float`
or `double` (primitive or boxed), except comparisons with `null` and the NaN test
`d != d`.

Floating point numbers cannot represent most decimal fractions exactly. Arithmetic
operations introduce rounding error, so two values that are mathematically equal may
not compare as equal with `==`. The canonical example:

```gosu
// Noncompliant - 0.1 + 0.2 is not exactly 0.3 in IEEE 754
var result = 0.1 + 0.2
if (result == 0.3) { ... }

// Compliant - use an epsilon tolerance
if (Math.abs(result - 0.3) < 1e-9) { ... }

// Compliant - use BigDecimal for exact decimal arithmetic
var a = new BigDecimal("0.1")
var b = new BigDecimal("0.2")
if (a.add(b).compareTo(new BigDecimal("0.3")) == 0) { ... }
```

</details>
<details>
<summary>floating-future examples</summary>

Flags a call returning a `Future` (including `CompletableFuture` and Guava's
`ListenableFuture`) used as a bare statement. Nothing checks whether the work succeeded, and
its exceptions vanish. The return type is resolved, not guessed from the method name.

Not reported, because no new work starts: calls on `java.util` maps, collections and queues
that hand back a stored future, such as `put` and `remove`, and `get()`, `orElse()` or `orElseThrow()` on an
`Optional`.

```gosu
// Noncompliant
executor.submit(task)
CompletableFuture.supplyAsync(work).thenAccept(\ r -> print(r))  // failure is dropped

// Compliant
var future = executor.submit(task)
return executor.submit(task)
executor.submit(task).get()
CompletableFuture.supplyAsync(work).whenComplete(\ r, ex -> report(r, ex))
```

</details>
<details>
<summary>foreach-modify examples</summary>

Detects when a collection is mutated while being iterated in a for-each loop.

Calls to add, addAll, remove, removeAll, clear, retainAll, addFirst, addLast,
removeFirst, removeLast, put, putAll on the same collection variable that is the iterable in the
enclosing for-each loop cause ConcurrentModificationException.

### Flagged - modifying the iterable collection
```gosu
function example() {
  var list = new ArrayList<String>(){"a", "b", "c"}
  for (item in list) {
    if (item == "b") {
      list.remove(item)  // VIOLATION: modifying 'list' during iteration
    }
  }
}
```

### Not flagged - modifying a different collection
```gosu
function example() {
  var source = new ArrayList<String>(){"a", "b", "c"}
  var toRemove = new ArrayList<String>()
  for (item in source) {
    if (item == "b") {
      toRemove.add(item)  // OK: modifying 'toRemove', not 'source'
    }
  }
}
```

### Not flagged

A mutation inside a lambda that a JDK collection or map stores (`callbacks.add(\ -> list.clear())`: it
runs later, if at all, not as part of this iteration; a domain `runner.add(\ -> ...)` may run it at once, so
it does not count), and a mutation that is directly
followed by `return`, by a `break` that ends this loop (not just a `switch` case) or
by a `throw` that nothing inside the loop catches: the iterator is never advanced again.

### Not flagged - collections made for this

A variable whose declared type is a `CopyOnWriteArrayList`, `CopyOnWriteArraySet`,
`ConcurrentMap`, `ConcurrentLinkedQueue`, `ConcurrentLinkedDeque`,
`ConcurrentSkipListSet`, `BlockingQueue` or `BlockingDeque` (or a subtype of
one) is never reported: iterating them while changing them is allowed. A `List` variable that
happens to hold a `CopyOnWriteArrayList` is still reported, because only the declared type is seen.
A collection whose type does not resolve is not reported either.

### Scope limitation

Tracks identifiers and field chains, including mixed `this._list`/`_list`
spellings. Different receiver chains are kept separate; aliases and method-returned
collections are not tracked. Element replacement via `List.set()` is not structural
and is not flagged.

</details>
<details>
<summary>format-arg-count examples</summary>

Flags `String.format()` calls where the number of placeholders does not match the
number of arguments. `printf` and `Formatter.format` are not checked, and neither
are patterns with explicit argument indexes (`%1$s`), non-literal patterns or a
pre-built argument array.

A mismatch between the placeholder count and the argument count
is almost always a bug - either a placeholder was added/removed without updating the
arguments, or vice versa.

```gosu
// Noncompliant - 2 placeholders, 3 arguments
var msg = String.format("Name: %s, Age: %d", {name, age, extra})

// Noncompliant - 3 placeholders, 2 arguments
var msg = String.format("%s scored %d out of %d", {name, score})

// Compliant - counts match
var msg = String.format("Name: %s, Age: %d", {name, age})

// Compliant - %% and %n do not consume arguments
var msg = String.format("Rate: %.1f%% %n", {rate})
```

</details>
<details>
<summary>frozen-log-level examples</summary>

Flags `static` fields set from a logger level check, in the declaration
(`static var _debug = LOG.DebugEnabled`) or by later assignment. The field freezes the level,
so changing it at runtime has no effect. Call the check where it is used.

Method and property forms are recognized for all levels, as are `isLoggable(level)` and
`isEnabled(level)`. A local variable is fine, as is a function that returns the check. A
write written as `MyClass.field = ...` is not checked. Missing level checks are covered by
`unguarded-log-call`.

```gosu
// Noncompliant
static var _debug = LOG.DebugEnabled

// Compliant
function work() {
  if (LOG.DebugEnabled) {
    LOG.debug("state=" + describe())
  }
}
```

</details>
<details>
<summary>future-get examples</summary>

Detects `Future.get()` calls that do not specify a timeout.

The zero-argument form `future.get()` blocks the calling thread
indefinitely until the future completes. If the future never completes -
due to a network hang, deadlock, or downstream failure - the thread is
stuck forever with no way to recover. The correct form is
`future.get(long, TimeUnit)`, which bounds the wait and lets the
caller handle a `TimeoutException`.

Covers all `java.util.concurrent.Future` subtypes by resolved type identity:
`java.util.concurrent.Future` itself, `CompletableFuture`, and Guava
`ListenableFuture`.

```gosu
// Noncompliant - blocks forever if the future never completes
var result = future.get()

// Compliant - bounded wait with explicit timeout
var result = future.get(5, TimeUnit.SECONDS)
```

</details>
<details>
<summary>hardcoded-ip-address examples</summary>

Flags string literals that contain a hardcoded IPv4 or IPv6 address.

IP addresses should not be embedded in source code. They belong in configuration
files, environment variables, or named constants so that they can be changed without
a code rebuild and are not accidentally committed to version control.

Known false positive: version strings that happen to match the IPv4
dotted-quad format (e.g. `"1.0.2.0"`) are flagged. Suppress or skip the rule for
files where this pattern appears intentionally.

```gosu
// Noncompliant
var host = "192.168.1.1"
var loopback = "::1"
var url = "http://10.0.0.1:8080/api"

// Compliant
var host = Config.get("server.host")
var loopback = InetAddress.getLoopbackAddress().getHostAddress()
```

</details>
<details>
<summary>hardcoded-line-separator examples</summary>

Flags string literals that hardcode a line separator (`"\n"`, `"\r"`,
or `"\r\n"`) and suggests `System.lineSeparator()` instead.

Hardcoded line separators couple the code to a specific platform. Unix line endings
(`"\n"`) produce wrong output on Windows, and Windows line endings (`"\r\n"`)
produce doubled newlines on Unix. `System.lineSeparator()` returns the correct
separator for the current platform at runtime.

```gosu
// Noncompliant
var lines = items.join("\n")
writer.write("\r\n")

// Compliant
var lines = items.join(System.lineSeparator())
writer.write(System.lineSeparator())
```

Only a literal that consists of the separator alone is reported; `"done\n"` is not.

A literal that only reads text is not reported: as an argument of `split`,
`contains`, `indexOf`, `lastIndexOf`, `replace`, `replaceAll`,
`startsWith`, `endsWith` or `equals` on a `String` (first argument only; the
replacement of `replace` is output and stays reported), the literal describes
the data being searched, not the platform. Swapping in `System.lineSeparator()` there would
make the call stop matching `\n`-only text on Windows.

</details>
<details>
<summary>hardcoded-uuid examples</summary>

Flags string literals that look like UUIDs - either the canonical 8-4-4-4-12
dashed form or the 32-char compact (no-dash) form. Useful in codebases that
want hardcoded identifiers moved into configuration, fixtures, or constants
named for their semantic role.

Detection is structural, not entropy-based. Any literal whose value contains
a substring matching either UUID shape is reported. There is no version
filtering - v1/v3/v4/v5 are all matched - and 32-char hex digests (e.g. MD5)
are indistinguishable from compact UUIDs and so are also flagged.

```gosu
// Noncompliant
var canonical = "550e8400-e29b-41d4-a716-446655440000"
var compact   = "550e8400e29b41d4a716446655440000"

// Compliant
var truncated = "550e8400-e29b-41d4"   // partial UUID, no full match
var notHex    = "550e8400-XXXX-41d4-a716-446655440000"
```

A UUID that is the whole initializer of a `final` field is not reported: that field is the
named constant the message asks for. A UUID inside a larger expression still is.

</details>
<details>
<summary>identity-compare-on-value examples</summary>

Flags `===` and `!==` comparisons where either operand is a `String`, a
boxed numeric wrapper, `BigDecimal`, or `BigInteger`.

Gosu inverts Java's equality operators: `==` already means value equality (it calls
`.equals()` for most types, and compares `BigDecimal` values numerically, ignoring
scale), and `===` means reference identity. A developer
reaching for `===` out of Java habit - expecting it to be the "strict" or "more correct"
comparison - silently gets identity comparison instead. For types like `BigDecimal`,
two values that are mathematically equal are almost never the same object instance, so the
comparison is nearly always `false` when the developer meant it to be `true`.

```gosu
// Noncompliant - two equal BigDecimal values are rarely the same instance;
// this is almost always false, even when a and b represent the same amount
var a = new BigDecimal("10.00")
var b = new BigDecimal("10.00")
if (a === b) { ... }

// Compliant - == compares by value
if (a == b) { ... }
```

`Character` operands are included, `Boolean` ones are not. Not flagged: comparisons
with `null`, and the identity fast path `a === b || a.equals(b)` (or
`a.compareTo(b) == 0`).

</details>
<details>
<summary>immutable-collection-null examples</summary>

Detects `null` arguments passed to immutable collection factory methods.

`List.of()`, `Set.of()`, and `Map.of()` (including `Map.ofEntries()`)
all throw `NullPointerException` if any argument is `null`. This is a deliberate
API contract - unlike their mutable counterparts (`ArrayList`, `HashMap`), the
immutable factories do not permit null elements, keys, or values.

### Flagged
```gosu
var list = List.of("A", null)          // NullPointerException at runtime
var set  = Set.of(null, "B")           // NullPointerException at runtime
var map  = Map.of("key", null)         // NullPointerException at runtime
```

### Not flagged
```gosu
var list = List.of("A", "B")           // no nulls - fine
var map  = new HashMap<>()             // mutable - nulls allowed
list.add(null)                         // mutable operation - not a factory call
```

</details>
<details>
<summary>incompatible-equality examples</summary>

Flags a `==` or `!=` whose operand types the compiler rejects, such as
`String == Integer`, `File == Date`, `List == Map` or `int == null`.

Meant for code that has not been compiled yet, for example code written by a language model:
the Gosu compiler reports these comparisons as errors, but gslint keeps going after an error and
would otherwise say nothing about them. The rule reads the compiler's own verdict, so it flags
exactly the comparisons the compiler refuses and never a pair that Gosu converts implicitly.

Off by default; turn it on with `--enable-rules incompatible-equality`.

Not flagged: pairs the compiler accepts (`Integer == Long`, `BigDecimal == int`),
a reference type compared with `null` (`Integer == null`), strict identity
(`===` and `!==`), and any comparison with an operand whose type could not be resolved.

```gosu
// Noncompliant
if (name == count) { ... }       // String compared with Integer
if (file == createdOn) { ... }   // File compared with Date
if (retries == null) { ... }     // retries is an int, which is never null

// Compliant
if (name == count.toString()) { ... }
if (retries == 0) { ... }
if (boxedRetries == null) { ... }   // Integer can be null
```

</details>
<details>
<summary>indexed-removal examples</summary>

Flags `list.remove(i)` where `i` is the for-each loop variable: later elements shift
left, so the loop skips or misses elements. Only `java.util.List` receivers are checked.

```gosu
// Noncompliant
for (i in 0..|list.Count) {
  if (someCondition) {
    list.remove(i)
  }
}

// Compliant - iterating backwards
for (i in (list.Count - 1)..0) {
  list.remove(i)
}
```

Also not flagged: removing some other index, a boxed `Integer` loop variable (it removes by
value), and a removal directly followed by `return`, a `break` that ends the loop, or an
uncaught `throw`.

</details>
<details>
<summary>inline-collection-call examples</summary>

Flags method calls made directly on an inline collection or map literal.

Gosu brace-literal syntax creates a new `List` (or `Map`) on every execution.
When a method is called directly on that literal - `{"Hello","World"}.contains(greeting)` -
the collection is allocated, used once, and discarded. This is wasteful and almost always
indicates that the collection should be a named constant or, for membership checks, a
constant `Set` for O(1) lookup.

```gosu
// Noncompliant
if ({"Hello", "World"}.contains(greeting)) { ... }
var n = {"a", "b", "c"}.size()

// Compliant
private static final Set<String> GREETINGS = {"Hello", "World"} as Set<String>
if (GREETINGS.contains(greeting)) { ... }
```

A list literal is flagged only when every element is a literal; one holding variables or calls
is left alone.

</details>
<details>
<summary>integer-division-to-floating examples</summary>

Flags `var` declarations with a floating-point type (`double`/`float`)
whose initializer is an integer division - the quotient is truncated to an integer
before it gets widened to the declared type, silently discarding the fractional part.

Gosu computes `a / b` using integer division when both operands are integral variables or
expressions. Only the already-truncated result gets converted to `double`/`float`
afterward - by then the fractional part is gone for good (runtime, Gosu 1.18.7: two `int`
variables holding 3 and 2 give 1.0). An integer literal operand takes the target type instead, so
`var average : double = total / 2` gives 1.5 and is not reported. Widening at least one operand
before the division runs (so the division itself happens in floating-point) fixes it.

```gosu
// Noncompliant - both operands are int; division truncates before widening to double
var average : double = totalScore / count

// Noncompliant - casting the whole quotient doesn't help; the truncation already happened
var average : double = (totalScore / count) as double

// Compliant - widen an operand first so the division itself is floating-point
var average : double = totalScore as double / count
var average : double = totalScore / (count as double)
```

</details>
<details>
<summary>interval-boundary-confusion examples</summary>

Flags inclusive `..` range literals that start at `0` and whose right-hand side is a
`.size()`, `.length()`, or `.Count` call. A range that starts at another value
(for example `1..items.Count` over 1-based positions) is not reported.

Gosu provides `0..n` (inclusive upper bound) and `0..|n`
(exclusive upper bound). When the upper bound is a size or length, the intent
is almost always exclusive - iterating indices 0 through n-1. Using `..`
instead of `..|`  silently causes an off-by-one and typically an
`IndexOutOfBoundsException` at runtime.

```gosu
// BAD - iterates 0 through items.size() inclusive
for (i in 0..items.size()) { ... }

// GOOD - exclusive upper bound
for (i in 0..|items.size()) { ... }

// GOOD - 1-based positions, the inclusive end is the last item
for (n in 1..items.size()) { use(items.get(n - 1)) }
```

</details>
<details>
<summary>java-final-override examples</summary>

Flags Gosu methods that override a `final` Java method.

The override is matched to the Java method by name and parameter types, so overriding a non-final
overload of a name that also has a final overload is not reported.

A Java method marked `final` establishes a contract that subclasses must
not override it. When a Gosu class extends a Java class and overrides a final method,
it violates this contract. The compiler rejects this too, but lint continues past compile
errors by default, so this rule names the problem in the lint report.

```gosu
// Noncompliant - Thread.join() is final
class Worker extends java.lang.Thread {
  override function join() { }
}

// Compliant - run() is not final
class Worker extends java.lang.Thread {
  override function run() { }
}
```

</details>
<details>
<summary>java-style-cast examples</summary>

Flags a Java-style cast such as `(String) o`.

Gosu casts with `as`: `o as String`. A type in parentheses before an expression is
not a cast in Gosu. The compiler guesses what was meant and treats it as a type conversion, which
can behave differently from the checked cast a Java developer expects (a conversion may change the
value, a cast only changes how it is viewed). Writing `as` says what you mean.

Not flagged: the Gosu `as` cast, and ordinary parentheses around an expression such as
`(a + b) * 2` or `(a) + 1`.

Mirrors the Gosu compiler warning `MSG_LIKELY_JAVA_CAST`, which is normally only
visible in an IDE.

```gosu
// Noncompliant
var s = (String) o

// Compliant
var s = o as String
```

</details>
<details>
<summary>jdk-clock-read examples</summary>

Flags code that reads the JVM wall clock directly - `new Date()`,
`Calendar.getInstance()`, `java.time` `now()` - so a team can see where JDK
dates are created.

The rule only reports the JDK construction. It does not say what to use instead, because
that depends on the platform. Gosu's `Date.Now` (and `Date.Today`,
`Date.Yesterday` and `Date.Tomorrow`, which are built on it) reads
`IEntityAccess.getCurrentTime()`, which returns `new Date()` by default. A larger
framework can override that hook so tests or batch runs can move "now" to a chosen date, and
the `Date.*` properties then follow it. A framework does not have to override it:
without an override, those properties read the JVM clock like `new Date()` does. A team
can also pair this rule with its own that names the replacement.

Disabled by default. The rule cannot tell a clock read used for business
logic from one used to time code (a start and end `Date` subtracted to log a duration),
because that depends on intent. It flags both. Suppress the rule where a direct clock read is
wanted:
`@SuppressWarnings("gslint:jdk-clock-read")` on a function, constructor, field or
whole class, including a method or field of an anonymous class.

### Flagged

  - `new Date()`, including an anonymous subclass
  - `Calendar.getInstance(...)` and `Calendar.Instance`, also through a subclass
  - `new GregorianCalendar()`, and with only a time zone and/or locale
  - `now()` and `now(ZoneId)` on the `java.time` types, and `Instant.now()`
  - The JVM-backed `Clock` factories (`systemUTC()`, `systemDefaultZone()`,
      `system(zone)` and the `tick...(zone)` methods)
  - `System.currentTimeMillis()` passed into a date, also in arithmetic:
      `new Date(System.currentTimeMillis() - ttl)`,
      `cal.TimeInMillis = System.currentTimeMillis()`
  - A constructor of your own `Date` or `GregorianCalendar` subclass that reads the
      clock through `super()`, written or implicit

### Not flagged

  - `new Date(millis)` for any other value, and `GregorianCalendar` constructors
      given date fields
  - `System.currentTimeMillis()` passed to `Duration` or `Period`, such as
      `Duration.ofMillis(System.currentTimeMillis() - start)`
  - Other uses of `System.currentTimeMillis()` and `System.nanoTime()`, including
      through a local variable: the rule follows no data flow
  - `now(Clock)`, where the caller chose the clock, and `Date.Now`,
      `Date.Today`, `Date.Yesterday` and `Date.Tomorrow`, which go through
      Gosu's replaceable clock hook instead of calling the JVM directly
  - A method of your own that only shares a name, such as your own static `getInstance`
  - A `Date` subclass that comes from a jar, and Joda-Time

```gosu
// Noncompliant
var created = new Date()
var stamp = new Timestamp(System.currentTimeMillis())
var cal = Calendar.getInstance()
var today = LocalDate.now()
var clock = Clock.systemUTC()

// Not flagged
var today = LocalDate.now(clock)
var start = System.nanoTime()
var copy = new Date(other.Time)
```

</details>
<details>
<summary>jvm-global-default-mutation examples</summary>

Flags changes to the JVM-wide default `Locale` or `TimeZone`:
`Locale.setDefault(...)`, `Locale.Default = ...`, `TimeZone.setDefault(...)`
and `TimeZone.Default = ...`.

The default is shared by every thread in the JVM. Changing it in one request, job or test
silently changes date, number and text formatting everywhere else, including in code that runs
at the same time. Pass the `Locale` or `TimeZone` explicitly to the code that needs
it instead.

Flagged in functions, constructors, property accessors, blocks, field initializers and
`.gsp` top-level code. Reading the default (`Locale.getDefault()`,
`var tz = TimeZone.Default`) is not flagged, and neither is a class of your own with a
`Default` property or a `setDefault` method. Only direct changes to `Locale`
and `TimeZone` are covered; other JVM-wide settings such as
`System.setProperty` are the job of `system-property-env-scope`.

A test-setup class that must change the default can suppress the finding with
`@SuppressWarnings("gslint:jvm-global-default-mutation")`.

```gosu
// Noncompliant
function formatPrice(price : double) : String {
  Locale.setDefault(Locale.GERMANY)
  return String.format("%.2f", new Object[] {price})
}

// Compliant
function formatPrice(price : double) : String {
  return String.format(Locale.GERMANY, "%.2f", new Object[] {price})
}
```

</details>
<details>
<summary>lock-not-in-finally examples</summary>

Flags `lock()` calls inside a `try` body when the enclosing
`try-finally` block is absent or its `finally` clause contains
no matching `unlock()` call for each acquired receiver.

Receiver matching covers identifiers and field chains, including mixed implicit and
`this.`-qualified fields. Aliases and reassignment are not tracked, so a lock acquired
through a local copy (`var l = _lock; l.lock()`) and released as `_lock.unlock()`
is reported even though it is the same lock. When either side is computed, such as
`getLock().lock()`, an unlock in finally is accepted conservatively because the rule
cannot establish whether the receivers differ.

This is a presence check per receiver, not a count of runtime acquisitions. Mutually
exclusive branches and balanced release/reacquire sequences must not be mistaken for
reentrant locking. Reentrant hold counts are therefore not checked. Cleanup in nested
finally blocks also counts, even when a statement that can throw runs between the
`lock()` and the nested `try` and would leave the lock held. Acquisitions and
releases inside deferred lambdas do not count toward the enclosing try. This rule does not
prove control-flow coverage.

If an exception is thrown between `lock()` and `unlock()`,
the lock is never released and any thread that subsequently tries to acquire
it will deadlock. Placing `unlock()` in a `finally` block
guarantees release even when the protected code throws.

```gosu
// Noncompliant - unlock() skipped if doWork() throws
try {
  _lock.lock()
  doWork()
} catch (Exception e) { handle(e) }

// Compliant - unlock() always runs
try {
  _lock.lock()
  doWork()
} finally {
  _lock.unlock()
}

// Also compliant - lock() before try is the standard Java idiom
_lock.lock()
try {
  doWork()
} finally {
  _lock.unlock()
}
```

</details>
<details>
<summary>log-entry-exit examples</summary>

Flags trace/debug log calls at function boundaries that announce method entry
or exit - scaffolding that typically outlives its usefulness as a system
stabilizes.

Only `trace()` and `debug()` calls are checked; higher levels
(info, warn, error) are left alone. The rule inspects only the first five and
last five statements of each function body, since entry/exit logging is nearly
always placed at the boundaries.

```gosu
// Noncompliant
function processPayment(amt : BigDecimal) {
  LOG.debug("Entering processPayment")
  // ...
  LOG.trace("Exiting processPayment")
}

// Compliant
function processPayment(amt : BigDecimal) {
  LOG.debug("Processing payment of " + amt)
  // ...
}
```

A message matches when it is the function's name, or starts with a word such as "entering",
"started", "begin", "exiting", "leaving", "finished" or "returning from" (or an arrow such as
`>>>`). So `LOG.debug("Started 3 worker threads")` is flagged too. Only string
literals, including templates, in top-level statements of functions and constructors are checked: a log inside a
`try` body is not.

</details>
<details>
<summary>malformed-string-interpolation examples</summary>

Flags malformed string interpolation syntax in Gosu string literals.

Three patterns are detected:

  - **Unclosed ${** - an interpolation opening with no matching
      closing brace.
  - **Mismatched delimiter** - ${ closed with ] or
      ) instead of a closing brace.
  - **Bare $identifier** - $ followed directly by an
      identifier name; the correct form wraps it in ${...}.

The compiler normally rejects the first two itself, so the bare `$identifier` is the
case to expect.

A $ that is clearly not interpolation is left alone: one that directly follows
a letter or digit (a binary class name such as com.example.Outer$Inner) and one the
author escaped with a backslash (\$amount).

```gosu
// Noncompliant - bare $identifier; use ${name} instead
var msg = "Hello $name, welcome!"


// Compliant - use string concatenation or correct ${...} syntax
var msg = "Hello " + name + ", welcome!"
var msg = "Value is " + value
```

</details>
<details>
<summary>malformed-suppression examples</summary>

Flags `@SuppressWarnings("gslint:...")` annotations with a mistake in them. Values for other
tools, such as `"unchecked"`, are ignored. A suppression names one rule and can carry metadata
after a semicolon:

```gosu
// Noncompliant
@SuppressWarnings("gslint:empty-catch;until=2027-3-1")          // not a yyyy-MM-dd date
@SuppressWarnings("gslint:empty-catch;untill=2027-03-01")       // unknown key
@SuppressWarnings("gslint:until=2027-03-01;reason=old API")     // no rule name
@SuppressWarnings("gslint:empty-catch;until=${Suppressions.DATE}") // a template cannot be evaluated

// Compliant
@SuppressWarnings("gslint:empty-catch")
@SuppressWarnings("gslint:empty-catch;until=2027-03-01;ticket=PET-123")
@SuppressWarnings({"gslint:empty-catch;reason=retried by the caller", "gslint:null-return"})
```

### Metadata

  - `reason`: free text. Put it in double quotes when it contains a semicolon.
  - `until`: the last day the suppression is valid, as `yyyy-MM-dd`. From the next day on
      the finding is reported again, marked "(suppression expired yyyy-MM-dd)". So one commit can lint
      differently on different days. `--suppression-config expired=report` or
      `expired=ignore` changes that, and `asOf=yyyy-MM-dd` sets the date used as today
      (default: the machine's local date).
  - `kind`: `false-positive`, `accepted-risk` or `tech-debt`.
  - `ticket`: an issue key or URL.

### What a mistake does

  - Wrong metadata does not switch the suppression off. In particular, a suppression with an invalid
      `until` date never expires.
  - Without a rule name nothing is suppressed. There is no form that suppresses every rule.
  - A value that cannot be evaluated suppresses nothing. gslint cannot tell whether it was meant for
      gslint, so it is reported either way. The exception is a constant of the same class, written by
      its name and set to a plain string: gslint reads that text itself and stays quiet when it is for
      another tool.
  - An annotation that does not compile, for example because the class of its constant is missing from
      the class path, suppresses nothing either. It is reported only when the values are in braces;
      otherwise gslint cannot see it.
  - `gslint:sanitizes` marks a sanitizer and takes no metadata; adding some stops it working.
  - With `--suppression-config maxDate=yyyy-MM-dd`, a later `until` date is reported.

### Sharing metadata
Keep it in a constant and join it with `+`. One date then ends all those suppressions together:
```gosu
class Suppressions {
  public static final var PHASE1 : String = ";until=2027-03-01;ticket=PET-123;kind=tech-debt"
}

@SuppressWarnings("gslint:empty-catch" + Suppressions.PHASE1 + ";reason=retried by the caller")
function closeQuietly(file : Closeable) { ... }
```
The constant must be `public static final var`. Keep it in a class of its own: a constant in the
annotated class can no longer be read when that class refers to a missing type.

The findings do not change the exit code by themselves. A run limited with `--rules` reports
mistakes only when this rule is listed. To postpone a finding without touching the source, put it in a
baseline (`--write-baseline`). Metadata cannot be written in a baseline file, and gslint reads no
annotation other than `@SuppressWarnings`.

</details>
<details>
<summary>manual-stream-copy examples</summary>

Flags loops that manually copy a stream by calling `read()` and `write()`
inside the same loop body. Both receivers must be an `InputStream`, `OutputStream`,
`Reader`, `Writer` or NIO byte channel; unresolved receivers are not reported.

Manually copying a stream is verbose, error-prone (off-by-one on the byte count,
forgetting to flush), and reinvents functionality already provided by utility classes.
Use a dedicated copy utility instead:

```gosu
// Noncompliant
var buf = new byte[8192]
var n = input.read(buf)
while (n != -1) {
  output.write(buf, 0, n)
  n = input.read(buf)
}

// Compliant - delegate to a copy utility
StreamUtil.copy(input, output)
// or: IOUtils.copy(input, output)
// or: Files.copy(path, outputStream)
```

</details>
<details>
<summary>map-returns-collection examples</summary>

Detects `map()` calls whose lambda returns a collection, producing a nested
collection that is never flattened.

When a `map()` lambda returns a `List`, `Set`, or other collection,
the result is a collection-of-collections (e.g. `List<List<T>>`). If the caller
does not subsequently flatten the result, this is almost always unintentional and leads
to type errors or unexpected behaviour. The idiomatic fix is to replace `map + flatten`
with `flatMap`, or to explicitly call `.flatten()` on the result.

Only a receiver that is an `Iterable` or an array is checked, and only a lambda that returns a
`java.util.Collection` (the type Gosu's `flatMap` accepts). A domain class's own
`map`, `Optional.map`, a `Stream` and a receiver whose type is missing are left alone.

### Flagged
```gosu
var nested = widgets.map(\w -> w.getItems())  // returns List<List<String>> - never flattened
```

### Not flagged
```gosu
var flat = widgets.map(\w -> w.getItems()).flatten()       // directly chained flatten
var xs   = widgets.map(\w -> w.getItems()); xs.flatten()  // flattened via local variable
var names = widgets.map(\w -> w.getName())                // lambda returns a scalar
```

</details>
<details>
<summary>no-base-to-string examples</summary>

Flags a `.toString()` call whose receiver's resolved static type never declares its own
`toString()` anywhere between it and `java.lang.Object`. The same check applies to
the implicit conversions Gosu performs for string interpolation (`"${obj}"`) and string
concatenation (`"x" + obj`), which are far more common than an explicit call.

Unless a class overrides `toString()`, calling it produces the default
`ClassName@hexhash` format inherited from `Object` - a memory-address-derived
string that is almost never what the caller actually wanted to print, log, or compare.

Array, `Stream`, and `Optional` receivers are deliberately out of scope here:
`tostring-misuse` covers explicit `toString()` calls on them with more specific
advice. An array in interpolation or concatenation is reported by neither rule. Enum receivers are also excluded:
`Enum.toString()` is itself a real override (it returns the constant's name), so an enum
constant is never missing a meaningful `toString()`. Abstract-class and interface
receivers are skipped too - the runtime object is always a concrete subtype that may supply
its own `toString()`. So is a class whose superclass is missing from the classpath: the
superclass may override `toString()`, and there is no way to see it.

```gosu
class Widget {
  var _id : int
}

// Noncompliant - Widget never overrides toString(), so this prints "Widget@1a2b3c4d"
print(new Widget().toString())

// Noncompliant - the same default toString() runs implicitly here
var w = new Widget()
print("widget: ${w}")
print("widget: " + w)

class LabeledWidget {
  var _label : String
  override function toString() : String {
    return _label
  }
}

// Compliant - LabeledWidget overrides toString() with something meaningful
print(new LabeledWidget().toString())
```

</details>
<details>
<summary>null-to-empty-string examples</summary>

Flags `str != null ? str : ""` ternary patterns that can be replaced with the
Gosu Elvis operator `str ?: ""`.

The Elvis form is shorter, self-documenting, and eliminates the risk of accidentally
using a different variable in the condition and the then-branch (a copy-paste bug that
the ternary form allows).

```gosu
// Noncompliant
var display = name != null ? name : ""
var display = name == null ? "" : name

// Compliant
var display = name ?: ""
```

</details>
<details>
<summary>precision-loss-narrowing-cast examples</summary>

Flags narrowing casts to `int`/`Integer` from wider numeric types that silently
lose precision.

Casting a `long`, `double`, `float`, `BigDecimal`, or
`BigInteger` to `int` silently truncates or overflows the value. Gosu does not
narrow implicitly: assigning or passing a wider value without `as` is a compile error,
which this rule also reports when linting such a file.

```gosu
// Noncompliant - explicit narrowing cast
var count : int = totalRows as int        // totalRows is long; overflows silently above 2^31
var truncated : int = 1.9 as int          // loses fraction - result is 1, not 2


// Compliant - use safe conversion helpers
var count : int = Math.toIntExact(totalRows)   // throws on overflow
var rounded : int = Math.round(1.9f)            // explicit rounding
var fromBd : int = bigDecVal.intValueExact()    // throws on fraction
```

</details>
<details>
<summary>prefer-object-utils examples</summary>

Suggests `ObjectUtils` helpers for hand-written null checks. Reports only when
`org.apache.commons.lang3.ObjectUtils` resolves, and only methods that version has.

Null-check chains of at least 3 operands (`minOperands`) map to `allNotNull`,
`anyNull`, `allNull` or `anyNotNull`; null defaults map to `getIfNull` or
`firstNonNull`.

```gosu
// Noncompliant
if (a != null and b != null and c != null) { ... }
var name = nickname != null ? nickname : "unknown"
if (title == null) { title = "untitled" }

// Compliant
if (ObjectUtils.allNotNull(a, b, c)) { ... }
var name = ObjectUtils.getIfNull(nickname, "unknown")
title = ObjectUtils.getIfNull(title, "untitled")
```

By default only locals and parameters are rewritten, since moving a field, property or method
read can change behavior. `--rule-config prefer-object-utils:allowFieldReads=true` also
rewrites reads of plain fields, never properties or method calls.

Also not flagged: a variable tested twice, a later check that depends on an earlier one
(`a != null and a.b != null`), and code already using `?:`.

</details>
<details>
<summary>prefer-string-utils examples</summary>

Suggests `StringUtils` helpers for hand-written string checks.
The rule only reports when `org.apache.commons.lang3.StringUtils` resolves in the
analyzed project, and only suggests methods that exist there and are not deprecated.

```gosu
// Noncompliant
if (name == null or name.isEmpty()) { ... }
var label = name == null or name.isBlank() ? "n/a" : name
if (code != null and code.equalsIgnoreCase("ok")) { ... }
var clean = text == null ? "" : text.trim()

// Compliant
if (StringUtils.isEmpty(name)) { ... }
var label = StringUtils.defaultIfBlank(name, "n/a")
if (StringUtils.equalsIgnoreCase(code, "ok")) { ... }
var clean = StringUtils.trimToEmpty(text)
```

Gosu's own `s.HasContent` and `s.NotBlank` are not offered as alternatives:
they throw a NullPointerException when `s` is null, so they are not a drop-in for a
null-safe check. `s?.trim()` is equivalent to `StringUtils.trim(s)`, and the message
says so.

Hand-written checks are rewritten only for local variables and parameters of type
`String`: anything else could behave differently once it is read fewer times.
`not StringUtils.isEmpty(x)` and `StringUtils.isBlank(x) == false` are reported for
any argument (use `isNotEmpty` / `isNotBlank`). Also not flagged:
`trim()`-based blank checks (they treat Unicode whitespace differently from
`isBlank`), truncation and case-folding comparisons (they throw on null where the
library does not), and an `equalsIgnoreCase` call whose argument is not a literal.

</details>
<details>
<summary>process-spawn examples</summary>

Detects code that spawns OS processes via `Runtime.exec()` or
`new ProcessBuilder(...)`.

Shelling out to OS processes is fragile (platform-specific paths, encoding
differences, resource leaks if the process is not properly waited on) and a
common source of command-injection vulnerabilities when command strings are
assembled from user input.

### Flagged
```gosu
Runtime.getRuntime().exec("ls -la")        // VIOLATION
var pb = new ProcessBuilder({"cmd", "/c", "dir"})  // VIOLATION
```

### Not flagged
```gosu
myService.exec(query)   // unrelated exec() call on a non-Runtime type
```

Config, for code where these calls are intended, such as a wrapper around an external tool (both empty by default):

  - `allowedPackages` - comma-separated glob patterns matched against the package name
  - `allowedClasses` - comma-separated glob patterns matched against the class name,
      fully-qualified or simple. Classes nested in an allowed class, named or anonymous, are
      allowed too. A program is allowed by its file name.

A `*` matches any text, but the dot before it is literal: `petstore.cli.*` covers
subpackages only, and `petstore.cli*` covers `petstore.cli` as well.

</details>
<details>
<summary>pure-result-unused examples</summary>

Flags a bare call statement whose only effect is its return value, so discarding it discards the
whole call. `s.trim()` never edits `s`, and `list.orderBy(...)` returns a new list
while `list.sort(...)` sorts in place. Checked, by resolved type:

  - Instance methods of `String`, `BigDecimal`, `BigInteger`,
      `LocalDate`, `LocalDateTime`, `LocalTime`, `ZonedDateTime`,
      `OffsetDateTime`, `Instant`, `Duration` and `Period`.
  - `Optional.map`, `flatMap`, `filter`, `or`, `orElse` and
      `orElseGet`.
  - Gosu collection enhancements that build or query a value, such as `orderBy`,
      `where`, `map`, `toList`, `reverse` and `firstWhere`.

```gosu
// Noncompliant - trim() returns a new String, the result is thrown away
name.trim()

// Noncompliant - orderBy returns a new list, it does not sort 'people'
people.orderBy(\ p -> p.Name)

// Noncompliant - plusDays returns a new LocalDate, 'due' is unchanged
due.plusDays(1)

// Compliant - the result is kept
name = name.trim()
var sorted = people.orderBy(\ p -> p.Name)

// Compliant - sort() sorts the list in place, so a bare statement is correct
people.sort(\ a, b -> a.Name < b.Name)
```

A discarded `list.map(\ x -> save(x))` does run the block; the message suggests
`each()`.

Not flagged: in-place methods (`sort`, `shuffle`), void calls,
`Optional.orElseThrow`, `single` and `singleWhere`, static calls, mutable types,
your own enhancements, unresolved types, `*.` expansion calls (see
`expansion-result-unused`), and calls in a `try` that has a `catch`.

</details>
<details>
<summary>redundant-size-check examples</summary>

Detects redundant comparisons of collection.size() against non-negative bounds.

Since size() can never return a negative value, certain comparisons are always
true or always false:
- `size() >= 0` &rarr; always true (pointless guard)
- `size() > -1` &rarr; always true (same)
- `size() < 0` &rarr; always false (never happens)
- `size() <= -1` &rarr; always false (same)

The reversed spellings, such as `0 <= size()`, are flagged too.

Meaningful comparisons (`size() > 0`, `size() >= 1`, `size() == 0`) are not flagged.

### Flagged - always-true comparison
```gosu
function example() {
  var list = new ArrayList<String>()
  if (list.size() >= 0) {  // VIOLATION: always true; size is never negative
    return true
  }
}
```

### Flagged - always-false comparison
```gosu
function example() {
  var list = new ArrayList<String>()
  if (list.size() < 0) {  // VIOLATION: always false; size is never negative
    return true
  }
}
```

### Not flagged - meaningful comparison
```gosu
function example() {
  var list = new ArrayList<String>()
  if (list.size() > 0) {  // OK: checks for non-empty; can be false
    return true
  }
}
```

These comparisons also cause JaCoCo branch-coverage noise: the impossible branch (always-true
false-arm, or always-false true-arm) will always appear red in coverage reports.

</details>
<details>
<summary>reflection-use examples</summary>

Flags use of Java reflection (`java.lang.reflect.*`), Gosu's `TypeSystem`
API, and Gosu's `ReflectUtil` invocation API. All three mechanisms bypass
compile-time type safety: they can't be verified at compile time, break silently when
class/method names change, and carry a measurable runtime overhead.

### What is flagged by default

  - **Java Class introspection:** `Class.forName(...)`,
      `.getMethod(...)`, `.getDeclaredField(...)`,
      `.getConstructor(...)`, etc. on `java.lang.Class`, and the property
      forms such as `c.Methods`
  - **Java reflect invocation:** `method.invoke(...)`,
      `field.get(...)`, `field.set(...)`,
      `.setAccessible(true)`, `constructor.newInstance(...)`
  - **Java method handles (`java.lang.invoke`):** `MethodHandles.lookup()`,
      `publicLookup()`, `privateLookupIn(...)`, `reflectAs(...)`; the
      `Lookup` methods `findVirtual`, `findStatic`, `findConstructor`,
      `findClass`, `findVarHandle` and the other `find*` /
      `unreflect*` methods, `bind` and `defineClass`; and
      `handle.invoke(...)`, `invokeExact(...)`, `invokeWithArguments(...)`.
      Building a `MethodType` is not flagged, and neither is the logger idiom
      `MethodHandles.lookup().lookupClass()`. These are controlled by
      `checkJavaReflect`.
  - **Gosu TypeSystem API:** `TypeSystem.getByFullName(...)`,
      `TypeSystem.getByFullNameIfValid(...)`, etc.
  - **Gosu ReflectUtil API:** `ReflectUtil.invokeMethod(...)`,
      `ReflectUtil.invokeStaticMethod(...)`,
      `ReflectUtil.construct(...)`

### Configuration
```gosu
--rule-config reflection-use:checkJavaReflect=true,checkGosuTypeSystem=false,checkGosuReflectUtil=false,allowedMethods=getClass
```

  - `checkJavaReflect` (boolean, default `true`) - flag Java
      `java.lang.reflect.*`, `java.lang.Class` and `java.lang.invoke` calls
  - `checkGosuTypeSystem` (boolean, default `true`) - flag Gosu
      `TypeSystem.*` calls
  - `checkGosuReflectUtil` (boolean, default `true`) - flag Gosu
      `ReflectUtil.*` invocation calls
  - `allowedMethods` (comma-separated, default `""`) - method
      names to skip regardless of declaring type, e.g. `"getClass,getMethod"`

</details>
<details>
<summary>regex-bad-pattern examples</summary>

Flags literal regex patterns that will throw or can backtrack catastrophically (ReDoS), in
`Pattern.compile()`, `matches()`, `replaceAll()` and `replaceFirst()`:

  - **Invalid syntax**, such as `[a-Z]` or `(abc`. With a flags argument only an
      illegal range is checked.
  - **Nested quantifiers**, such as `(a+)+`.
  - **Overly broad**: the whole pattern is `.*` or `.+`.
  - **Case flag conflict**: `CASE_INSENSITIVE` with a single-case range.
  - **Ambiguous alternation** in a repeated group, such as `(cat|catch)+`.
  - **Chained wildcards**: three or more `.*` or `.+`.

```gosu
// Noncompliant
Pattern.compile("[a-Z]")
Pattern.compile("(\\w+\\s*)+")
Pattern.compile(".*")
Pattern.compile("(cat|catch)+")

// Compliant
Pattern.compile("[a-zA-Z]")
Pattern.compile("[a-z]+(?:\\s+[a-z]+)*")
```

</details>
<details>
<summary>regex-compile-in-loop examples</summary>

Detects regex compilation that repeats unnecessarily on every loop iteration.

`Pattern.compile()` is relatively expensive - it parses and compiles
the regex into an internal automaton. Calling it inside a loop wastes CPU on
every iteration. The same applies to `String.matches()`,
`String.replaceAll()`, and `String.replaceFirst()`: each of those
methods silently calls `Pattern.compile()` internally every time they
are invoked.

The fix is to extract the compiled `Pattern` into a
`private static final var` field so it is created once when the class loads
and reused on every call.

### Flagged - Pattern.compile() inside a for-each loop
```gosu
for (item in items) {
  var p = Pattern.compile("\\d+")   // VIOLATION: compiled every iteration
  if (p.matcher(item).matches()) { ... }
}
```

### Not flagged - pattern cached as a static field before the loop
```gosu
private static final var DIGITS = Pattern.compile("\\d+")  // compiled once

function process(items : List<String>) {
  for (item in items) {
    if (DIGITS.matcher(item).matches()) { ... }   // OK
  }
}
```

### Scope notes

  - Only flags when the regex argument is a string literal for
      `matches`/`replaceAll`/`replaceFirst`. When the regex
      comes from a variable it may already be a pre-compiled wrapper, so the
      call is skipped to avoid false positives.
  - `String.split()` is intentionally excluded - many split calls use
      trivial single-character delimiters where the overhead is negligible and
      flagging would produce too much noise.
  - Handles for-each, while, and do-while loops.

</details>
<details>
<summary>self-argument-call examples</summary>

Flags a call that passes its own receiver as the argument, where the result is fixed or the
call changes nothing useful: `x.equals(x)`, `list.addAll(list)`,
`names.removeAll(names)`, `a.compareTo(a)`.

```gosu
// Noncompliant
if (name.equals(name)) { ... }       // always true
items.addAll(items)                  // a list: appends a copy of itself
items.removeAll(items)               // empties the collection

// Compliant
if (name.equals(other)) { ... }
items.addAll(moreItems)
```

It usually means a typo: the author meant a second variable. The checked calls are
`equals`, `equalsIgnoreCase`, `compareTo` and `compareToIgnoreCase`;
`containsAll`, `retainAll`, `removeAll` and `addAll` on a collection;
`putAll` on a map; and the static `Objects.equals(a, a)`.

The receiver and the argument must be the same plain variable (a local, a parameter or a
field named directly). Anything with a call, an index or a property getter in it is not
compared, because it may produce a different value each time. A call is reported only when the
resolved method is the contract method: a class that declares its own `equals(Money)` or a
collection subclass with its own `addAll(MyBag)` is not flagged, and neither is any call
whose receiver type does not resolve.

This rule is meant for production code. A unit test that checks the equals contract on
purpose (`assertTrue(a.equals(a))`) is reported like any other call; suppress it with
`@SuppressWarnings("gslint:self-argument-call")`.

</details>
<details>
<summary>static-member-via-instance examples</summary>

Flags a static property or field read through an object instead of through its type.

A static member belongs to the type, so there is only one copy no matter how many objects
exist. Writing `inst.COUNT` or `this.COUNT` makes it look like each object has its
own value, which misleads the reader and hides that changing it affects every user of the type.
Write `MyType.COUNT` (or just `COUNT` from inside the class).

Only static properties and fields are flagged. Calling a static method through an
instance is not, because the Gosu compiler does not warn about that.

Mirrors the Gosu compiler warnings `MSG_NON_STATIC_ACCESS_OF_STATIC_MEMBER` and
`MSG_NON_STATIC_ACCESS_WITH_IDENTIFIER_OF_STATIC_MEMBER`, which are normally only visible
in an IDE.

```gosu
class Counter {
  static var COUNT : int

  function bump(other : Counter) : int {
    return other.COUNT          // Noncompliant: reads a static through an object
  }
  function read() : int {
    return Counter.COUNT        // Compliant
  }
}
```

</details>
<details>
<summary>system-exit examples</summary>

Flags calls that terminate the JVM: `System.exit()`, `Runtime.exit()`,
and `Runtime.halt()`.

All three terminate the entire JVM process immediately. In application or library code
this is almost always a mistake:

  - It prevents the caller from handling shutdown gracefully.
  - It makes unit testing impossible - the test runner is killed along with the code.
  - In a container or application server the whole process dies, not just the one request.

Prefer throwing an exception or returning an error code so the caller can decide
how to handle the situation.

```gosu
// Noncompliant
function shutdown() {
  System.exit(1)
}

// Noncompliant - Runtime.halt() is worse; it skips shutdown hooks entirely
function shutdownHard() {
  Runtime.getRuntime().halt(1)
}

// Compliant
function shutdown() {
  throw new IllegalStateException("service is shutting down")
}
```

Config, for code where these calls are intended, such as a command line entry point (both empty by default):

  - `allowedPackages` - comma-separated glob patterns matched against the package name
  - `allowedClasses` - comma-separated glob patterns matched against the class name,
      fully-qualified or simple. Classes nested in an allowed class, named or anonymous, are
      allowed too. A program is allowed by its file name.

A `*` matches any text, but the dot before it is literal: `petstore.cli.*` covers
subpackages only, and `petstore.cli*` covers `petstore.cli` as well.

</details>
<details>
<summary>system-property-env-scope examples</summary>

Restricts JVM property and environment reads (`System.getProperty`, `System.getenv`,
`Boolean.getBoolean`, `Integer.getInteger`, `Long.getLong`) to configured
packages/classes.

Direct reads from JVM properties and environment variables are often intended to stay in a
small bootstrap/configuration layer. Allowing them throughout the codebase makes tests harder,
spreads deployment-specific concerns into business logic, and complicates future migration to
injected configuration.

This rule is project-specific and therefore disabled by default. With none of the keys
below it skips every file and logs one warning. Configure it with one or more of:

  - `allowedPackages` - comma-separated glob patterns matched against the package name
  - `allowedClasses` - comma-separated glob patterns matched against the enclosing class
      name (fully-qualified and simple name are both checked). Classes nested in an allowed
      class, named or anonymous, are allowed too.
  - `denyAll=true` - flag every monitored call in every file, for code that must read
      no property or environment variable at all; any allowlist that is also set is ignored

A `*` matches any text, but the dot before it is literal: `com.example.config.*`
covers subpackages only, not `com.example.config` itself. `com.example.config*` covers both.

```gosu
// Noncompliant with allowedPackages=com.example.config*
package com.example.feature
function loadFlag() : String {
  return System.getenv("FEATURE_FLAG")
}

// Compliant
package com.example.config
function loadFlag() : String {
  return System.getenv("FEATURE_FLAG")
}
```

The `methods` key lists which methods are restricted, as bare names without a class:
`getProperty`, `getenv`, `getBoolean`, `getInteger` and `getLong`
by default, and `System`'s `getProperties`, `setProperty` and
`clearProperty` on request. Monitoring `getProperties` also flags a read of
`System.Properties`. `methods=getProperty,getenv` leaves the
`Boolean`/`Integer`/`Long` reads out. A name that is not recognized is skipped
with one warning. Each name is matched only on its own class, so a domain
`Setting.getBoolean("x")` is not flagged.

</details>
<details>
<summary>thread-primitives examples</summary>

Detects direct use of low-level threading primitives: `Thread`, `Runnable`,
`ExecutorService` and related types.

Raw threading primitives are error-prone and hard to test. Projects should prefer
higher-level concurrency abstractions (e.g. async frameworks, message queues, reactive
pipelines) and restrict direct thread management to a single dedicated layer.

This rule is disabled by default because threading primitives are legitimate
in infrastructure and framework code. Enable it selectively for application-layer modules
where direct thread management is an architectural violation.

Subtypes match too, including your own classes that implement `Runnable` or
`Callable`.

### Flagged
```gosu
var _t : Thread = null                        // field of thread type
var t = new Thread(\-> { doWork() })           // Thread instantiation
var pool = Executors.newFixedThreadPool(4)    // Executors factory call
var ex : ExecutorService = getPool()          // local var of thread type
```

### Not flagged
```gosu
Thread.sleep(100)     // use thread-sleep rule for this
Thread.currentThread()
```

</details>
<details>
<summary>thread-sleep examples</summary>

Flags blocking sleep calls: `Thread.sleep()` and `TimeUnit.sleep()`.

Both block the calling thread for a fixed duration. This is almost always the wrong tool:

  - It ties up a thread that could be doing useful work.
  - The actual wait is unpredictable - the thread may sleep longer than requested.
  - It makes tests slow and brittle: a sleep long enough to be reliable in CI is
      wasteful, and a sleep short enough to be fast is flaky.

Prefer event-driven coordination: `Object.wait`/`notify`,
`CountDownLatch`, `CompletableFuture`, or a scheduler.

```gosu
// Noncompliant - polling with sleep
function waitForReady() {
  while (!service.isReady()) {
    Thread.sleep(500)
  }
}

// Noncompliant - TimeUnit.sleep() delegates to Thread.sleep() and blocks the same way
function pause() {
  TimeUnit.MILLISECONDS.sleep(500)
}

// Compliant - event-driven
function waitForReady() {
  service.awaitReady(5, TimeUnit.SECONDS)
}
```

Config, for code where these calls are intended, such as a polling helper (both empty by default):

  - `allowedPackages` - comma-separated glob patterns matched against the package name
  - `allowedClasses` - comma-separated glob patterns matched against the class name,
      fully-qualified or simple. Classes nested in an allowed class, named or anonymous, are
      allowed too. A program is allowed by its file name.

A `*` matches any text, but the dot before it is literal: `petstore.cli.*` covers
subpackages only, and `petstore.cli*` covers `petstore.cli` as well.

</details>
<details>
<summary>tomap-no-merge examples</summary>

Detects `toMap()` calls that omit a merge function, which throws
`IllegalStateException` at runtime if the key mapper produces
duplicate keys.

`Collectors.toMap(keyMapper, valueMapper)` (two-argument form) provides no
strategy for handling duplicate keys: the collector throws immediately. The three-argument
form `toMap(keyMapper, valueMapper, mergeFunction)` lets the caller decide how to
combine duplicate values, making it safe for data where key uniqueness is not guaranteed.
Only resolved `java.util.stream.Collectors` receivers are checked; unrelated domain
methods named `toMap` and unresolved receivers are left alone.

### Flagged
```gosu
items.stream().collect(Collectors.toMap(\i -> i.getId(), \i -> i))
// throws IllegalStateException if two items share an id
```

### Not flagged
```gosu
items.stream().collect(Collectors.toMap(\i -> i.getId(), \i -> i, \a, b -> b))
// merge function supplied - duplicate keys handled explicitly
```

</details>
<details>
<summary>tostring-misuse examples</summary>

Flags `.toString()` calls on types that do not produce meaningful output.

Three receiver categories are detected:

  - **Arrays** - `array.toString()` returns a JVM identity string like
      `[Ljava.lang.String;@1a2b3c4d`, not the array contents. Use
      `Arrays.toString(arr)` or `Arrays.deepToString(arr)` for nested arrays.
  - **Streams** - `stream.toString()` returns an opaque pipeline description,
      not the elements. Collect to a list first.
  - **Optional** - `optional.toString()` is an implementation detail
      (`"Optional[value]"` or `"Optional.empty"`), not a user-facing format.
      Use `.orElse(...)` or `.map(...).orElse(...)`.

Types that properly override `toString()` - `String`, `List`,
`Map`, and most domain objects - are not flagged.

```gosu
// Noncompliant - prints "[Ljava.lang.String;@1a2b3c4d"
var names = new String[]{"Alice", "Bob"}
print(names.toString())

// Noncompliant - prints opaque stream description
print(Arrays.stream(names).toString())

// Noncompliant - prints "Optional[Alice]" rather than the value
print(maybeName.toString())

// Compliant
print(Arrays.toString(names))
print(nameList)
print(maybeName.orElse("unknown"))
```

</details>
<details>
<summary>typeof-equality examples</summary>

Flags `typeof x == Foo` and `typeof x != Foo`: an exact-runtime-type test where
the author usually meant `typeis`.

```gosu
// Noncompliant: true only when x is exactly a Dog, false for a subclass of Dog
if (typeof x == Dog) { ... }

// Compliant: true for a Dog or any subtype, and x is narrowed to Dog inside the block
if (x typeis Dog) { ... }
```

The two are not interchangeable: `typeof` matches the exact type only, `typeis`
also matches subtypes. The message says which it is: for a final type (such as
`String` or an enum) the tests agree; for any other type the finding asks whether the
exact type is really intended. For `typeof x != Foo` the equivalent is the negation,
`not (x typeis Foo)`, and the message names that form.

This rule is off by default. Turn it on with `--enable-rules typeof-equality`.

Not flagged: `typeof a == typeof b`, a comparison with something that is not a type
literal, a primitive type such as `int` or `void` (Gosu does not allow
`typeis` with a primitive, so there is nothing to suggest), a type literal that does not resolve, any `typeof` test inside an instance
`equals(Object)` (where an exact-class check is the standard guard), and
`x.Class == Foo` or `getClass()` comparisons (a Java idiom with legitimate uses).

</details>
<details>
<summary>unguarded-log-call examples</summary>

Detects `log.debug()` and `log.trace()` calls that are not wrapped in a
corresponding `isDebugEnabled()` / `isTraceEnabled()` guard.

Unguarded debug/trace calls cause argument expressions (string concatenation, method
invocations) to be evaluated even when the log level is disabled, wasting CPU in production.

Both the Java method-call form (`if (log.isDebugEnabled())`) and the Gosu property
form (`if (log.DebugEnabled)`) are recognized as valid guards.

### Flagged
```gosu
LOG.debug("user=" + user.getName())   // VIOLATION: no guard
LOG.trace("payload=" + serialize())   // VIOLATION: no guard
```

### Not flagged
```gosu
if (LOG.isDebugEnabled()) {
  LOG.debug("user=" + user.getName()) // OK: inside guard
}
if (LOG.DebugEnabled) {
  LOG.debug("user=" + user.getName()) // OK: Gosu property form
}
LOG.info("server started")            // OK: info/warn/error not guarded
```

### Configuration

  - `allowCheapArgs` (boolean, default `false`) - when `true`,
      unguarded debug/trace calls whose arguments are all "cheap" (string/numeric/boolean
      and null literals, feature literals, variables, parameters and fields of primitive, wrapper
      or String type or of a type that does not resolve, concatenation of cheap values, or
      template strings with only cheap interpolations)
      are not flagged. Property accesses, with or without a receiver, and method calls
      are always considered expensive.
  - `cheapTypes` (comma-separated, default empty) - additional fully-qualified
      type names to treat as cheap when `allowCheapArgs` is enabled. Useful for
      structured logging where arguments like `Map` or `List` are passed by
      reference and never stringified. Type arguments are stripped before matching, so a
      parameterized map matches `java.util.Map`.

Usage: `--rule-config unguarded-log-call:allowCheapArgs=true,cheapTypes=java.util.Map`

### Recognized guards

  - The whole condition: `if (log.isDebugEnabled()) { ... }`.
  - Part of an `&&` chain: `if (log.DebugEnabled && x != null) { ... }`.
      An `||` chain is not a guard.
  - An early exit: `if (not log.DebugEnabled) { return }` (or `throw`) guards the
      statements that follow it in the same block.
  - A cached flag, in any of those three places: a `final` field of the same class set from
      a `final` static logger, as in
      `private static final var DEBUG : boolean = LOG.DebugEnabled`. If either one is not
      `final` the call is still reported, and the message says so. The flag keeps the level
      it had when the class was initialized.

The check must be on the logger the call uses: `if (other.DebugEnabled) { log.debug(..) }`
is reported, and a local copy of a logger counts as another logger. A check of either level counts
for both `debug()` and `trace()`. In the `&&` and early-exit forms, assigning to
the logger ends the guard, and a call inside a lambda or anonymous class is not guarded.

Not recognized: a ternary condition, a `continue` or `break` early exit, a flag held
in a local or instance field or declared by another class, and other spellings such as
`isDebugOn()`.

Custom rules can reuse this analysis through `GuardAnalysis`.

</details>
<details>
<summary>unsafe-static-formatter examples</summary>

Flags `static` fields whose type is a thread-unsafe formatter class.

`SimpleDateFormat`, `DateFormat`, `DecimalFormat`, and
`NumberFormat` are not thread-safe. Sharing a single instance across threads
via a `static` field causes silent data corruption and race conditions under
concurrent access.

Prefer one of:

  - Instance-level (non-static) formatters - one per object or created on demand.
  - `ThreadLocal<SimpleDateFormat>` if a static field is truly required.
  - `java.time.format.DateTimeFormatter` - immutable and thread-safe by design.

```gosu
// Noncompliant - shared mutable formatter; data corruption under concurrent access
static var _fmt : SimpleDateFormat = new SimpleDateFormat("yyyy-MM-dd")

// Compliant - instance-level field
var _fmt : SimpleDateFormat = new SimpleDateFormat("yyyy-MM-dd")

// Compliant - ThreadLocal wrapper
static var _fmt : ThreadLocal<SimpleDateFormat> =
  ThreadLocal.withInitial(\-> new SimpleDateFormat("yyyy-MM-dd"))

// Compliant - DateTimeFormatter is immutable and thread-safe
static var _fmt : DateTimeFormatter = DateTimeFormatter.ofPattern("yyyy-MM-dd")
```

</details>

### security

| Token | Detects |
|-------|---------|
| `command-injection` | Detects function parameters that flow to Runtime.exec() or new ProcessBuilder() without sanitization. Best-effort heuristic, not a sound/complete taint-tracking engine. |
| `eval-usage` | Flags eval(...) expressions, which compile and run text at run time. |
| `gosu-restrictions` | Flags types, packages, members and language features that Gosu's restrictions do not allow, on any supported Gosu version. *(disabled by default - activate with `--enable-rules gosu-restrictions`)* |
| `gson-unsafe-type-dispatch` | Flags custom Gson deserializers that read a JSON type label and resolve classes dynamically from it. |
| `hardcoded-crypto-key` | Flags a hardcoded string, also through getBytes() or toCharArray(), passed as the first argument of a SecretKeySpec, PBEKeySpec, DESKeySpec, DESedeKeySpec or IvParameterSpec constructor. |
| `hardcoded-hex-token` | Flags string literals containing long, high-entropy runs that may be hardcoded secrets or tokens. |
| `hidden-unicode` | Flags bidirectional control and invisible Unicode characters that make source display differently from how it compiles. |
| `insecure-random` | Flags 'new java.util.Random()' - use SecureRandom for security-sensitive randomness. |
| `insecure-tls` | Flags SSLContext.getInstance() requests for deprecated protocol versions (SSL, SSLv2, SSLv3, TLSv1, TLSv1.0, TLSv1.1). |
| `insecure-tls-trust` | Flags named and anonymous classes implementing HostnameVerifier or X509TrustManager, and blocks used as a HostnameVerifier, which are commonly used to disable TLS validation. |
| `jackson-default-typing` | Flags enableDefaultTyping(), activateDefaultTyping() and setDefaultTyping() calls on a Jackson ObjectMapper or mapper builder, which allow gadget-chain deserialization attacks. |
| `log-injection` | Detects unsanitized HTTP request values flowing to log calls - enables log injection attacks via newline characters. Best-effort heuristic, not a sound/complete taint-tracking engine. |
| `null-cipher` | Flags new NullCipher() instantiation - a no-op debugging stub that silently disables all encryption. |
| `path-traversal` | Detects function parameters and model-declared sources flowing to file-system operations without proper validation. Best-effort heuristic, not a sound/complete taint-tracking engine. |
| `sql-injection` | Detects function parameters flowing to SQL execution without proper parameterization. Best-effort heuristic, not a sound/complete taint-tracking engine. |
| `xxe-unsafe-factory` | Flags DocumentBuilderFactory, SAXParserFactory, XMLInputFactory, TransformerFactory and SchemaFactory instances that are not hardened against XXE - they resolve external entities by default. |
| `zip-slip` | Flags ZipEntry.getName() used as a file path without canonicalization, enabling directory traversal via crafted ZIP archives. |

<details>
<summary>command-injection examples</summary>

Detects function parameters that flow to `Runtime.exec()` or
`new ProcessBuilder()` without sanitization.

Parameters are treated as untrusted. Their values are followed within one function
through local variables, assignments, string concatenation, and mutable object mutation
(e.g. StringBuilder.append) to the dangerous sink call.

This is a best-effort heuristic that catches direct, obvious flows - it is not a sound
or complete taint-tracking engine, and a clean result here is not a security guarantee.

```gosu
// Noncompliant - parameter flows directly to exec
function run(cmd : String) {
  Runtime.getRuntime().exec(cmd)
}

// Noncompliant - parameter flows through a local variable
function run(name : String) {
  var cmd = "rm -rf " + name
  Runtime.getRuntime().exec(cmd)
}

// Compliant - no parameter, hardcoded command
function safeRun() {
  Runtime.getRuntime().exec("ls -la")
}
```

</details>
<details>
<summary>eval-usage examples</summary>

Flags `eval(...)`, which compiles and runs a string as Gosu code at run time.

Code built from a string escapes compile-time checking, and if any part of the string comes
from a user, a request or a file, it lets that input run arbitrary code with the application's
permissions. Call the code directly, or look up a fixed set of operations by name.

Every `eval(...)` is flagged, whatever its argument: in functions, constructors,
property accessors, blocks, field initializers, annotation arguments and `.gsp` top-level code. An unqualified
call to a method of your own named `eval` is flagged too, because Gosu parses it as the
keyword; `this.eval(...)` calls the method and is not flagged.

Suppress a deliberate use with `@SuppressWarnings("gslint:eval-usage")`.

```gosu
// Noncompliant
function addPrices(first : String, second : String) : Object {
  return eval(first + " + " + second)
}

// Compliant
function addPrices(first : int, second : int) : int {
  return first + second
}
```

</details>
<details>
<summary>gosu-restrictions examples</summary>

Flags code that Gosu's restrictions would not let run: types, packages, members and language
features that are not on an allow list. Use it to check scripts and rules written by people who
should not reach the file system, the network, threads or reflection.

Gosu 1.18.18 added `gw.lang.parser.restrictions.Restrictions`, which rejects such code when
it is compiled. This rule reports the same things from a lint run, with the same messages. On older
Gosu versions it uses a built-in copy of the 1.18.18 rules; from 1.18.18 on it asks Gosu itself.
This is a check of source code, not a sandbox: it does not stop anything at run time.

The `baseline` profile allows `java.lang`, `java.util`, `java.math`,
`java.text`, `java.time` and a few more, minus dangerous types such as
`System`, `Thread` and `Class`, and denies all five language features below. A type
that is on neither list is flagged too, **including your own classes**, so allow your packages:
`--rules gosu-restrictions --rule-config gosu-restrictions:allow=com.example.petstore.**`.
Types declared in the file being checked are always allowed.

Checked: imports, every written or inferred type, class headers and signatures, method calls,
property reads and writes, constructors, and language features. Each problem is reported once per line.
Only the member named at the call is checked: denying `Pet#setAge` does not stop an allowed
method that sets the age itself.

A static property or field used by
its bare name counts like the qualified form: `Default = zone` in a subclass of
`java.util.SimpleTimeZone` is a write of `java.util.TimeZone.Default`, and `PI` after
`uses java.lang.Math#PI` is a read of `java.lang.Math.PI`. In an expansion such as
`pets*.feed()`, a rule may name the element type, as for `pet.feed()`.

Configuration (lists are comma-separated):

  - `profile`: `baseline` (default), or `empty` to allow only what you list
  - `allow`: `pkg.Type`, `pkg.*` (one package) or `pkg.**` (with
      subpackages)
  - `deny`: the same forms, plus `pkg.Type#member` and `pkg.Type#<init>` for
      constructors. A deny rule wins over an allow rule. A member rule also covers subtypes, and
      `#getName` covers reading the property `Name`.
  - `withoutBaselineDeny`: baseline deny rules to drop, written exactly as in the finding,
      such as `java.io.**`. The types in it still need an `allow` rule.
  - `allowFeatures`: `TYPEOF`, `FEATURE_LITERAL`, `EVAL`, `DYNAMIC`,
      `STRUCTURAL`
  - `configFile`: a `.properties` file with the keys above, relative to the working
      directory. Lists given directly are added to the file's; a `profile` given directly
      replaces the file's.

A setting that makes no sense, such as an `allow` rule that a deny rule cancels completely, is
reported as an error.

In a string or a `.gst` file, some expressions, usually ones right after a `<` or
`$`, cannot be checked. This rule reports each of them, even a harmless one. Split the text to fix it:
`"<" + "${name}>"`, or `<%= "<" %>${name}>` in a `.gst` file.

A type that does not resolve is not reported, because nothing is known about it; an import of one
is, if a deny rule names it. Run with the full classpath for a complete check.

As in Gosu, calling `toString()`, `hashCode()` or `equals()` on an object of a Gosu
class that does not override it is a finding about `gw.lang.reflect.gs.IGosuObject`. To allow
that, set `withoutBaselineDeny=gw.lang.reflect.**` and add `gw.lang.reflect.gs.IGosuObject`
to `allow`.

`eval` is also reported by `eval-usage`. Suppress with
`@SuppressWarnings("gslint:gosu-restrictions")`; if the authors of the code are not trusted,
search for that annotation.

```gosu
// Noncompliant
function readName(path : String) : String {
  return new java.io.File(path).read()
}

// Compliant
function shortName(name : String) : String {
  return name.substring(0, 3)
}
```

</details>
<details>
<summary>gson-unsafe-type-dispatch examples</summary>

Flags custom Gson deserializers that read a type label from JSON and resolve classes dynamically.
A `get("type")` on a receiver known to be something other than Gson, such as a `Map`, is
not counted.

Gson is safe by default - it does not provide a built-in feature equivalent to Jackson
default typing. The risk appears only when application code recreates polymorphic type
dispatch manually, typically by reading a JSON field such as `"type"` and feeding it
into `Class.forName(...)` or another dynamic type lookup API before delegating back to
Gson for object construction.

```gosu
// Noncompliant - untrusted JSON controls which class is instantiated
class UnsafeDeserializer implements JsonDeserializer {
  function deserialize(json : JsonElement, typeOfT : Object, context : JsonDeserializationContext) : Object {
    var obj = json.getAsJsonObject()
    var className = obj.get("type").getAsString()
    var clazz = Class.forName(className)
    return context.deserialize(obj.get("data"), clazz)
  }
}

// Compliant - external labels map to an explicit allowlist
class SafeDeserializer implements JsonDeserializer {
  function deserialize(json : JsonElement, typeOfT : Object, context : JsonDeserializationContext) : Object {
    var obj = json.getAsJsonObject()
    var kind = obj.get("type").getAsString()
    var allowed = {"user" -> String, "order" -> Integer}
    var clazz = allowed.get(kind)
    return context.deserialize(obj.get("data"), clazz)
  }
}
```

</details>
<details>
<summary>hardcoded-crypto-key examples</summary>

Flags hardcoded string literals passed directly to cryptographic key construction APIs.

A hardcoded cryptographic key or IV embedded in source code is exposed to anyone
with access to the compiled JAR or repository history. There is no legitimate production
use of a string literal as a key - keys must be loaded from a secrets manager, key store,
or environment configuration at runtime.

Targeted key-spec constructors: `SecretKeySpec`, `DESKeySpec`,
`DESedeKeySpec`, `IvParameterSpec`, `PBEKeySpec`. A key held in a variable
or constant (`KEY.getBytes()`) is not followed.

```gosu
// Noncompliant - key embedded as a string literal
function aesKeyFail() : SecretKeySpec {
  return new SecretKeySpec("mysupersecretkey16".getBytes(), "AES")
}

// Compliant - key loaded from external source
function aesKeyPass(keyBytes : byte[]) : SecretKeySpec {
  return new SecretKeySpec(keyBytes, "AES")
}
```

</details>
<details>
<summary>hardcoded-hex-token examples</summary>

Flags string literals containing a long, high-entropy alphanumeric run that looks like a hardcoded
API token, key or secret, including one after a provider prefix such as `sk_live_` or
`ghp_`. A run needs at least one letter and enough digits. Literals containing `"://"`
are skipped as URLs. The message shows only a short prefix, so it does not leak the secret.

Configurable via `--rule-config`:

  - `minLength` - minimum run length (default `20`)
  - `entropyThreshold` - minimum Shannon entropy in bits/char (default `4.0`;
      about 3.5 also catches hex tokens, MD5s and UUIDs)
  - `minDigitRatio` - minimum share of digits in a run (default `0.10`)
  - `ignorePureHex` - skip runs made only of hex digits, such as digests and git SHAs
      (default `false`)

```gosu
// Noncompliant
var stripe = "fake_key_4eC39HqLyjWDarjtT1zdp7dc"
var bare   = "AbCdEf1234GhIjKl5678MnOpQrSt"

// Compliant
var magic    = "DEADBEEFCAFEBABEDEADBEEF"     // low entropy
var name     = "getUserAccountByEmailAddress" // no digits
var shortVal = "a3f9b2c1"                     // too short
```

</details>
<details>
<summary>hidden-unicode examples</summary>

Flags bidirectional control characters, invisible characters, odd line breaks and raw control
characters in Gosu source - the characters that make code display differently from how
it compiles ("Trojan Source").

**Why it matters.** Bidirectional (bidi) controls change the order in which an editor or
review page shows text without changing what the compiler reads. Zero-width characters make two
names that look identical different. Some line-break and control characters act on a viewer or
terminal but not on the compiler. Gosu is looser than Java here: an invisible character in code
silently becomes part of an identifier.

**Character sets.** Each character belongs to one tier; the first matching tier wins.

  - **Bidi** - U+202A-U+202E and U+2066-U+2069. Flagged everywhere.
  - **Line breaks** - U+2028, U+2029, U+0085. Flagged everywhere.
  - **Control** - C0 and C1 controls except tab and newline, plus DEL (form feed included).
      Flagged everywhere.
  - **Joiners and marks** - ZWNJ, ZWJ, LRM, RLM and the Arabic letter mark. Flagged in code
      and comments; allowed in strings by default because Persian, Indic and emoji text need them.
  - **Invisible** - every other default-ignorable character (zero-width space, BOM, soft
      hyphen, variation selectors, tag characters, ...). Flagged in code and comments, and in
      strings unless listed in `allowInStrings`.
  - **Odd spaces** - no-break space and other look-alike spaces. Flagged in code only.

An embedded `${ }` expression counts as code. In strings, the England, Scotland and Wales
flag emoji are allowed; any other tag characters are flagged.

```gosu
// Noncompliant - a zero-width space (U+200B) sits between "Ad" and "min", so this is a
// different variable from isAdmin. The raw character would appear inside the name.
var isAd<U+200B>min = false

// Compliant - visible text, or an explicit escape inside a string
var isAdmin = false
var label = "a\u200Bb"
```

Write a hidden character inside a string as an escape such as `\u200B`; a code point of
U+10000 or above needs two (a surrogate pair, `\uDB40\uDC67`). Each offending line gets one
finding, and messages show characters as `U+XXXX` with their Unicode name, never raw.

Configuration: `--rule-config hidden-unicode:allowInStrings=default,00AD,E0100-E01EF` -
hex code points or ranges allowed inside strings. `default` stands for the built-in list
`200C,200D,200E,200F,061C,FE0E,FE0F`; without it the value replaces that list, and an empty
value allows nothing. It applies only to the joiner and invisible tiers; bidi, line-break and
control characters cannot be allowed.

Suppression: `@SuppressWarnings("gslint:hidden-unicode")` on the class silences the
file, and on a function, constructor, field or nested class the lines of that declaration.

**Not flagged:** emoji and other visible non-ASCII text (including non-Latin identifiers),
and escape sequences written as plain text.

**Limits.** The rule does not detect look-alike letters from other scripts (Cyrillic U+0430
vs Latin a), and does not see files gslint does not lint (properties, XML, build scripts, Java).
Which characters are flagged where is gslint's own choice. A clean result does not guarantee that
the code displays the way it compiles.

References:

  - Unicode Bidirectional Algorithm: https://www.unicode.org/reports/tr9/
  - Unicode Security Mechanisms: https://www.unicode.org/reports/tr39/

</details>
<details>
<summary>insecure-random examples</summary>

Flags instantiation of `java.util.Random`.

`java.util.Random` uses a linear congruential generator whose output is
predictable given a few observed values. It must not be used for:

  - Security tokens, session IDs, CSRF tokens, or any secret material
  - Password generation or cryptographic key derivation
  - Lottery / gambling / fair-draw scenarios

Use `java.security.SecureRandom` instead. For high-throughput non-security
randomness (e.g. load-balancing jitter), `java.util.concurrent.ThreadLocalRandom`
is a faster alternative that at least avoids the shared-state contention of
`java.util.Random`.

```gosu
// Noncompliant
var rng = new Random()
var token = Long.toHexString(rng.nextLong())

// Compliant
var rng = new SecureRandom()
var token = Long.toHexString(rng.nextLong())
```

</details>
<details>
<summary>insecure-tls examples</summary>

Flags `SSLContext.getInstance()` called with a deprecated protocol version.

The argument may be a literal or a constant. `"SSL"` is flagged too.
Protocol versions SSLv2, SSLv3, TLSv1, and TLSv1.1 have known cryptographic
vulnerabilities (POODLE, BEAST, CRIME) and are deprecated by RFC 8996. Code that
explicitly requests one of these protocols downgrades security regardless of the
JVM's platform defaults. Use `TLSv1.2` or `TLSv1.3`.

```gosu
// Noncompliant - deprecated protocol versions
SSLContext.getInstance("SSLv3")   // POODLE
SSLContext.getInstance("TLSv1")   // BEAST / deprecated RFC 8996
SSLContext.getInstance("TLSv1.1") // deprecated RFC 8996

// Compliant
SSLContext.getInstance("TLSv1.2")
SSLContext.getInstance("TLSv1.3")
```

</details>
<details>
<summary>insecure-tls-trust examples</summary>

Flags classes that implement `HostnameVerifier` or `X509TrustManager`, and blocks
used as a `HostnameVerifier`,
both of which are commonly overridden to disable TLS certificate and hostname
validation - a critical security vulnerability.

A custom `HostnameVerifier` that returns `true` unconditionally or
a `X509TrustManager` with empty `checkServerTrusted` / `checkClientTrusted`
methods will silently accept any certificate or hostname, making the TLS connection
trivially vulnerable to man-in-the-middle attacks.

### Transitive interface detection (opt-in)

By default, only a class's own direct interfaces are checked - a class that inherits
`HostnameVerifier`/`X509TrustManager` through a superclass rather than
implementing it directly is not flagged. Set `checkTransitiveInterfaces=true` to also
check the class's supertype:
`--rule-config insecure-tls-trust:checkTransitiveInterfaces=true`

```gosu
// Noncompliant - accepts any hostname
class TrustAllVerifier implements HostnameVerifier {
  function verify(host : String, session : SSLSession) : boolean { return true }
}

// Noncompliant - accepts any certificate
class TrustAllManager implements X509TrustManager {
  function checkClientTrusted(chain : X509Certificate[], authType : String) {}
  function checkServerTrusted(chain : X509Certificate[], authType : String) {}
  function getAcceptedIssuers() : X509Certificate[] { return null }
}

// Compliant - use the system default trust manager
var tmf = TrustManagerFactory.getInstance(TrustManagerFactory.getDefaultAlgorithm())
tmf.init(null)
```

</details>
<details>
<summary>jackson-default-typing examples</summary>

Flags `ObjectMapper.enableDefaultTyping()`, `activateDefaultTyping()` and
`setDefaultTyping()` calls, on a mapper or a mapper builder,
that enable polymorphic deserialization and open gadget-chain attack vectors.

Default typing instructs Jackson to embed Java class names in serialized JSON and
reconstruct arbitrary class instances during deserialization. An attacker who controls
the input JSON can trigger instantiation of any class on the classpath, enabling
remote code execution via gadget chains (CVE-2017-7525 and related CVEs).

```gosu
// Noncompliant - any class on the classpath can be instantiated
var mapper = new ObjectMapper()
mapper.enableDefaultTyping()
mapper.activateDefaultTyping(validator)

// Compliant - no default typing; use explicit @JsonTypeInfo annotations instead
var mapper = new ObjectMapper()
var result = mapper.writeValueAsString(obj)
```

</details>
<details>
<summary>log-injection examples</summary>

Detects unsanitized HTTP request values that flow to log calls, enabling log injection attacks.

The untrusted sources are the `HttpServletRequest`
(javax or jakarta) `getHeader`, `getParameter`, `getParameterValues`,
`getQueryString`, `getRequestURI` and `getPathInfo`, in method or property
form; when the request type does not resolve, a receiver whose name contains "request" counts.
Their values are followed within one function through
local variables, assignments, string builders, and format operations to logger calls.

Attackers can inject fake log entries or disrupt log parsing by supplying newline
characters (e.g. `\r\n`) in request parameters that flow directly or indirectly
to log output.

This is a best-effort heuristic that catches direct, obvious flows - it is not a sound
or complete taint-tracking engine, and a clean result here is not a security guarantee.

```gosu
// Noncompliant - request parameter flows directly to log
function handleRequest(request : HttpServletRequest) {
  var user = request.getParameter("user")
  LOG.info(user)
}

// Noncompliant - request value flows through a string builder
function handleRequest(request : HttpServletRequest) {
  var msg = new StringBuilder("User: ")
  msg.append(request.getParameter("name"))
  LOG.info(msg.toString())
}

// Noncompliant - request value flows through String.format
function handleRequest(request : HttpServletRequest) {
  var msg = String.format("IP=%s", {request.getHeader("X-Forwarded-For")})
  LOG.warn(msg)
}

// Compliant - no request value, hardcoded message
function handleRequest(request : HttpServletRequest) {
  LOG.info("Request processed")
}
```

</details>
<details>
<summary>null-cipher examples</summary>

Flags instantiation of `javax.crypto.NullCipher`, a no-op cipher that performs
no encryption and has no legitimate production use.

`NullCipher` extends `Cipher` and passes data through without modification.
It is intended only for testing cipher pipeline wiring. Any code that constructs a
`NullCipher` in non-test code silently disables all encryption on that path.

```gosu
// Noncompliant - no encryption performed
var cipher = new NullCipher()

// Compliant - use a real cipher
var cipher = Cipher.getInstance("AES/GCM/NoPadding")
```

</details>
<details>
<summary>path-traversal examples</summary>

Flags function parameters, and sources declared with `--mad-model`, that reach file-system operations without validation, which can let a
caller use ".." sequences to reach files outside the intended directory. This is best-effort taint
analysis within one function: it catches direct flows, and a clean result is not a security
guarantee.

```gosu
// Noncompliant - parameter flows directly to File constructor
function download(filename : String) {
  var f = new File(filename)
  Files.readAllBytes(f.toPath())
}

// Noncompliant - parameter flows through array access to Paths.get
function openFile(parts : String[]) {
  Paths.get(parts[0])
}

// Compliant - the path is validated BEFORE any file object is built from it, and the
// function is declared as a sanitizer so the tool trusts it instead of guessing from
// its name (see the paragraph below the example).
@SuppressWarnings("gslint:sanitizes")
function validatePath(raw : String) : String {
  if (raw.contains("..")) { throw new IllegalArgumentException("Invalid path") }
  return raw
}

function download(filename : String) {
  var safe = validatePath(filename)
  Files.readAllBytes(Paths.get(safe))
}
```

The annotation clears taint for every taint-based rule; use
`"gslint:sanitizes:path-traversal"` to limit it to this rule. Sanitizing the result, as in
`new File(filename).getCanonicalPath()`, does not help: the raw value already built the
`File`.

**Known limitation:** on a receiver declared `dynamic.Dynamic`, only the
`java.nio.file.Files` method names are sinks, so `paths.get(userInput)` is not flagged.
The `dynamic-receiver` rule finds such declarations.

</details>
<details>
<summary>sql-injection examples</summary>

Detects function parameters that flow to JDBC methods without proper parameterization.

Parameters are treated as untrusted. Their values are followed within one function
through local variables, assignments, string concatenation, and format operations to the
dangerous sink call.

The sinks are `execute`, `executeQuery`, `executeUpdate`, `executeLargeUpdate`
and `addBatch` called with a SQL string on a `Statement`, and `prepareStatement` and
`prepareCall` on a `Connection`. A call with no SQL argument, such as
`PreparedStatement.addBatch()`, is not a sink.

SQL injection occurs when unsanitized data becomes part of a SQL command string,
allowing attackers to alter the query structure or bypass access controls.

This is a best-effort heuristic that catches direct, obvious flows - it is not a sound
or complete taint-tracking engine, and a clean result here is not a security guarantee.

```gosu
// Noncompliant - parameter flows into query string via concatenation
function getUser(id : int) {
  var query = "SELECT * FROM users WHERE id=" + id
  stmt.executeQuery(query)
}

// Noncompliant - parameter flows to prepareStatement template
function runProcedure(procName : String) {
  var call = "{call " + procName + "(?)}"
  conn.prepareCall(call)
}

// Compliant - bind parameters separate data from structure
function getUser(id : int) {
  var pstmt = conn.prepareStatement("SELECT * FROM users WHERE id=?")
  pstmt.setInt(1, id)
  pstmt.executeQuery()
}
```

</details>
<details>
<summary>xxe-unsafe-factory examples</summary>

Flags XML factories that are not hardened against XML external entity (XXE) attacks:
`DocumentBuilderFactory`, `SAXParserFactory`, `XMLInputFactory`,
`TransformerFactory` and `SchemaFactory`. By default they resolve external entities, so
hostile XML can read server files, make server-side requests or exhaust memory.

```gosu
// Noncompliant - XXE enabled by default
var factory = DocumentBuilderFactory.newInstance()
var builder = factory.newDocumentBuilder()

// Compliant - secure processing disables external entities
var factory = DocumentBuilderFactory.newInstance()
factory.setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, true)
var builder = factory.newDocumentBuilder()
```

Hardening is checked by exact name and value, so `setFeature(FEATURE_SECURE_PROCESSING, false)`
hardens nothing. Accepted calls:

  - `DocumentBuilderFactory`: `setFeature(FEATURE_SECURE_PROCESSING, true)` or
      `setFeature("http://apache.org/xml/features/disallow-doctype-decl", true)`
  - `SAXParserFactory`: either of the above, or both `external-general-entities` and
      `external-parameter-entities` set to `false`
  - `XMLInputFactory`: `setProperty(IS_SUPPORTING_EXTERNAL_ENTITIES, false)`,
      `setProperty(SUPPORT_DTD, false)` or `setProperty(ACCESS_EXTERNAL_DTD, "")`
  - `TransformerFactory`: `setFeature(FEATURE_SECURE_PROCESSING, true)`, or both
      `setAttribute(ACCESS_EXTERNAL_DTD, "")` and `setAttribute(ACCESS_EXTERNAL_STYLESHEET, "")`
  - `SchemaFactory`: `setFeature(FEATURE_SECURE_PROCESSING, true)`, or both
      `setProperty(ACCESS_EXTERNAL_DTD, "")` and `setProperty(ACCESS_EXTERNAL_SCHEMA, "")`

A feature name or value that is not a constant gets the benefit of the doubt. A factory put in a
field by a function must be hardened in that function. A factory created in a field initializer is
accepted when any constructor or function of the class hardens that field.

Known limits: a creator called through a member import (`uses ...DocumentBuilderFactory#newInstance`,
then a bare `newInstance()`) is not seen, and a factory passed straight into a call counts as the value
that call returns, so hardening the result also silences the factory that was passed in.

</details>
<details>
<summary>zip-slip examples</summary>

Flags use of `ZipEntry.getName()` (or `entry.Name`) as a file path component without canonicalization,
which allows directory traversal (zip-slip) attacks via crafted archive paths.

When a ZIP archive is extracted naively, an attacker can embed an entry with a name
such as `../../etc/passwd`. If that name is passed directly to `new File(outputDir, name)`
or `Paths.get(outputDir, name)`, the resulting path escapes the intended extraction
directory. The fix is to canonicalize the destination and verify it still starts with
the output directory.

The rule is silent when `startsWith` is called on a canonicalized path built from the
entry name, directly or through local variables (`getCanonicalPath`, `getCanonicalFile`,
`normalize` or `toRealPath`). The sinks are `new File` and `Paths.get`.

A guard counts for the entry whose path it tests, so a second entry needs its own. The tested
value must be the canonical path itself; only a trailing separator may be appended to it.

The rule accepts any `startsWith` on the canonical path and does not look at the other side. A
string prefix test without a trailing separator lets `../pets-backup/x` out of `/srv/pets`, so
end the directory with `File.separator`, or compare `Path` objects, which test whole path
components.

This is a best-effort heuristic, not a complete analysis. It follows local variables and a few steps
that keep a path intact inside one function, so a clean result is not a security guarantee: a guard in
another method, or a path built in a way the rule does not follow, can hide or invent a finding.

A function gets one finding, on the first sink the entry name reaches. When the flow cannot be
traced, each read of the name is reported instead.

```gosu
// Noncompliant - path traversal if name contains "../"
function extractFail(outputDir : File, entry : ZipEntry) : File {
  var name = entry.getName()
  return new File(outputDir, name)
}

// Compliant - canonical path verified before use, up to a directory boundary
function extractPass(outputDir : File, entry : ZipEntry) : File {
  var name = entry.getName()
  var dest = new File(outputDir, name)
  if (!dest.getCanonicalPath().startsWith(outputDir.getCanonicalPath() + File.separator)) {
    throw new IOException("Zip slip attack detected")
  }
  return dest
}
```

</details>

### style

| Token | Detects |
|-------|---------|
| `ambiguous-call-args` | Flags call sites with 3+ boolean or null literal arguments; suggests named parameters. |
| `anonymous-class` | Flags 'new IFoo() { ... }' anonymous class instantiations of single-abstract-method (SAM) interfaces. Prefer a Gosu block expression (`\ args -> { body }`) instead. |
| `block-parameter-ignored` | Flags lambda/block parameters that are declared but never referenced in the body. |
| `call-in-expansion` | Flags direct function calls inside ${} template expressions. |
| `comment-density` | Flags source files whose comment-to-code ratio falls below the configured minimum (default: 10%) when the file has at least minNcss code lines (default: 20). *(disabled by default - activate with `--enable-rules comment-density`)* |
| `constant-naming` | Flags constants not using UPPER_CASE naming convention. |
| `constructor-order` | Flags constructors that come after a method, or are split up by methods. |
| `embedded-tab` | Flags string literals containing a literal tab character (use \t instead). |
| `enhancement-modifies-state` | Flags enhancement methods that mutate the enhanced type's fields via this.field = ... *(disabled by default - activate with `--enable-rules enhancement-modifies-state`)* |
| `excessive-newlines` | Flags excessive consecutive blank lines in code (default threshold: 3). |
| `field-order` | Flags field declarations that appear after constructors or methods. |
| `file-header` | Checks that every source file has a comment header (// or /* */) before the first declaration containing a required substring. Requires 'contains' and 'commentStyle' config keys. *(disabled by default - activate with `--enable-rules file-header`)* |
| `foreach-index-math` | Flags manual counter variables incremented inside for-each loops - use the built-in 'index' clause instead. |
| `indent-alignment` | Flags statements whose indentation is inconsistent with the majority of their siblings in the same block. |
| `long-line` | Flags source lines exceeding the configured maximum length (default: 150 characters). |
| `max-file-size` | Flags source files exceeding the configured maximum size (default: 200 KB). *(disabled by default - activate with `--enable-rules max-file-size`)* |
| `max-function-lines` | Flags functions or constructors whose source span exceeds the configured maximum (default: 120 lines). |
| `max-lines` | Flags source files exceeding the configured maximum number of lines (default: 25,000). *(disabled by default - activate with `--enable-rules max-lines`)* |
| `max-ncss` | Flags source files whose non-commenting source statement count exceeds the configured maximum (default: 500). Blank lines and comment-only lines are excluded from the count. *(disabled by default - activate with `--enable-rules max-ncss`)* |
| `missing-newline-at-eof` | Flags source files that do not end with a newline character. *(disabled by default - activate with `--enable-rules missing-newline-at-eof`)* |
| `mutable-constant` | Flags static var fields with UPPER_SNAKE_CASE names that are not declared final. |
| `nested-ternary` | Flags ternary expressions whose then/else branch is itself a ternary; use if/else blocks instead. |
| `new-in-expansion` | Flags object allocation (new) inside ${} template expressions. |
| `override-grouping` | Flags '@Override' methods that are not grouped together with other overrides. |
| `package-naming` | Flags package names containing uppercase characters. |
| `print-statement` | Flags 'print' and 'println' statements; use a logging framework instead. |
| `property-getter-parens` | Flags 'property get X : T { ... }' getters, whose bodies static analysis cannot see; use 'property get X() : T'. *(disabled by default - activate with `--enable-rules property-getter-parens`)* |
| `property-vs-method` | Flags trivial properties that should use Gosu's 'var X : T' shorthand. |
| `redundant-cast` | Flags a cast that cannot change anything: 'x as T' where x already has type T, or a widening cast whose target type is already fixed. Disabled by default. *(disabled by default - activate with `--enable-rules redundant-cast`)* |
| `regex-simplifiable` | Flags str.matches() or str.replaceAll() with a literal pattern, where a built-in String method (equals, replace) would be clearer and safer. |
| `stack-trace-in-template` | Flags Throwable.getStackTrace() / .StackTrace reads inside ${} - the array stringifies to garbage; pass the throwable to the logger instead. |
| `string-plus-in-expansion` | Flags string concatenation (+) with a string literal inside ${} template expressions. |
| `this-consistency` | Flags inconsistent use of 'this' qualifier on member access within a class. |
| `undocumented-complex-function` | Flags functions whose cyclomatic complexity meets or exceeds minScore (default: 10) but whose documentation level is below minDocLevel (default: block). A well-documented complex function is a lower maintenance risk than an undocumented one. *(disabled by default - activate with `--enable-rules undocumented-complex-function`)* |
| `void-in-string-template` | Flags void-returning calls inside ${} template interpolations - the interpolation will be empty. |

<details>
<summary>ambiguous-call-args examples</summary>

Flags call sites where 3 or more arguments (configurable) are boolean or null literals,
making the call hard to read without knowing the function signature.

Example of the pattern this rule detects:
```gosu
someMethod(true, false, null, false, true)  // what do these mean?
```

Only positional literals count. A literal that is already passed by name (`:debug = false`)
is readable, so it is ignored: a fully named call is never reported, and a partly named call is
reported only when its remaining positional literals reach the threshold.

The preferred Gosu style is named parameters at the call site:
```gosu
someMethod(:enableLogging = true, :debug = false,
           :contextObject = null, :trace = false,
           :summarizeTiming = true)
```

For a qualified call to a Gosu method (`this.`, `obj.`, `Type.`), the
violation message includes the ambiguous parameter names. Constructor calls are not checked.
A call to a Java method is not reported: Gosu rejects named arguments there ("Parameter not
found"), so the suggested fix would not compile. When the callee cannot be resolved at all,
the message falls back to a generic suggestion.

The threshold is configurable via `--rule-config ambiguous-call-args:minAmbiguousArgs=N`
(default: 3). Setting it to 1 flags even single-boolean calls like `setEnabled(true)`.

</details>
<details>
<summary>anonymous-class examples</summary>

Flags anonymous classes (`new IFoo() { ... }`) on a single-method interface such as
`Runnable` or `Callable`, where a Gosu block (`\ args -> body`) works instead.
Abstract classes and interfaces with more than one method are not flagged.

Known limitation: a body that declares fields or refers to `this` is still flagged; suppress
it with `@SuppressWarnings`.

```gosu
// Noncompliant
var r = new Runnable() {
  override function run() {
    print("doing work")
  }
}

// Compliant
var r : Runnable = \ -> print("doing work")
```

</details>
<details>
<summary>block-parameter-ignored examples</summary>

Flags lambda/block expressions with declared parameters that are never referenced
in the body.

A block parameter that goes unused is misleading - it implies the body depends
on each element when it does not. The smell also suggests a potential logic error where
the developer forgot to use the value.

The parameter usually cannot simply be dropped: the method the block is passed to fixes
the block's signature, so `\ -> ...` where a one-parameter block is expected does not
compile. When the value is not needed, name the parameter with underscores only
(`\ _ -> ...`); such a name is never reported. A second unused parameter of the same
block needs a different spelling (`\ _, __ -> ...`), because `_` may appear only
once per block.

```gosu
// BAD - `item` is declared but never used
var names = customers.map(\ item -> "Unknown")

// GOOD - parameter is actually used
var names = customers.map(\ item -> item.Name)

// GOOD - the value is deliberately ignored
var labels = customers.map(\ _ -> "Unknown")
```

Configurable via `--rule-config block-parameter-ignored:allowTypes=Type1,Type2.method`:

  - `Type` - suppress for any method call on that receiver type, given as a simple
      name (an entry containing a dot is read as `Type.method`)
  - `Type.method` - suppress only for that specific method

Unresolved receivers never match an `allowTypes` entry.

</details>
<details>
<summary>call-in-expansion examples</summary>

Flags direct function calls inside a template interpolation expression (`${}`).

Self-calls inside string templates indicate processing logic buried in the template.
Extract the call to a local variable before the template for clarity and easier debugging.
Both the bare form `processName(value)` and the explicitly qualified form
`this.processName(value)` are flagged - they are the same call. Calling a block held in a
parameter, local or own field is flagged too.

Calls on some other receiver, like `name.trim()` or `list.size()`, are
allowed: simple accessor and utility calls on objects are idiomatic inside templates.

```gosu
// Noncompliant
var msg = "Result: ${formatOutput(data)}"

// Noncompliant - 'this.' does not change what the call does
var msg = "Result: ${this.formatOutput(data)}"

// Compliant
var formatted = formatOutput(data)
var msg = "Result: ${formatted}"

// Compliant - calls on another receiver are fine
var msg = "Name: ${name.trim()}"
```

</details>
<details>
<summary>comment-density details</summary>

Detects source files whose comment-to-code ratio falls below a configurable minimum.

A small file without comments is a stronger signal than a large file with comments.
This rule accounts for that by using a ratio (comment lines ÷ total non-blank lines)
rather than an absolute count, and only activates on files that exceed a minimum NCSS
threshold - so tiny files (e.g. simple enums or one-method interfaces) are never flagged.

Example: a file with 160 code lines and 5 comment lines has a 3% ratio, well below the
default 10% minimum.  A similar file with 25 comment lines would pass at 13%.

A nested block comment is one comment, and a
block-comment opener inside a string literal (for example `"/*"`) does not start one. A line
that holds code counts as code even when a comment sits beside it, such as a trailing `//`
comment. The one exception: the last line of a multi-line block comment counts as a comment even
when code follows the closing delimiter.

Configuration: `--rule-config comment-density:minNcss=20,minRatio=10`

Defaults: `minNcss=20` (gate), `minRatio=10` (percent)

</details>
<details>
<summary>constant-naming examples</summary>

Detects static final variables (constants) that do not follow UPPER_SNAKE_CASE naming convention.

Constants should be named with all uppercase letters and underscores separating words.
This rule applies to class-level variables that are declared both `static` and `final`.

### Flagged - constant not in UPPER_SNAKE_CASE
```gosu
public static final var maxRetries : int = 3           // Noncompliant - should be MAX_RETRIES
private static final var appVersion : String = "1.0"   // Noncompliant - should be APP_VERSION
static final var piValue : double = 3.14               // Noncompliant - should be PI_VALUE
```

### Not flagged - correct UPPER_SNAKE_CASE
```gosu
public static final var MAX_RETRIES : int = 3
private static final var APP_VERSION : String = "1.0"
static final var PI_VALUE : double = 3.14
```

### Not flagged - serialVersionUID

`serialVersionUID` is not reported: Java serialization requires that exact name.

### Not flagged - not a constant (not static final)
```gosu
public final var title : String = "Title"        // OK - not static
public static var appName : String = "App"       // OK - not final
private var _value : int = 0                     // OK - neither static nor final
```

</details>
<details>
<summary>embedded-tab examples</summary>

Flags string literals that contain a literal tab character (0x09) in the source text.

A literal tab embedded inside a quoted string is almost always accidental - introduced
by copy-pasting from a terminal, spreadsheet, or rich text editor. It is invisible in
most editors and indistinguishable from the intentional escape sequence `\t` without
careful inspection. Replace it with the explicit `\t` escape to make the intent clear.

A tab in the code of a template expression, inside `${ ... }` or
`<% ... %>`, is ordinary whitespace and is not flagged. A tab in a string written inside
that code, as in `"${name ?: 'no name'}"`, is flagged like any other.

```gosu
// Noncompliant - literal tab between "hello" and "world"
var msg = "hello	world"

// Compliant - explicit escape sequence makes the intent visible
var msg = "hello\tworld"
```

</details>
<details>
<summary>excessive-newlines examples</summary>

Flags runs of blank lines that exceed the configured limit when they appear
anywhere in the code: between statements, before closing braces, or at end of file.

A single blank line inside a function body is fine for grouping related statements,
but large gaps - whether trailing before a closing brace, or mixed in between code -
are almost always accidental editor artifacts that add noise without improving readability.

Three locations are checked:

  - **Between statements:** excessive blank lines in the middle of function logic.
  - **Before a closing brace:** blank lines immediately preceding a closing brace.
  - **End of file:** trailing blank lines after the last non-empty line.

The default limit is 3 consecutive blank lines.
Set a custom limit with `--rule-config excessive-newlines:maxBlankLines=N`.

### Flagged
```gosu
function foo() {
  doSomething()




  doSomethingElse()  // ← four blank lines between statements
}

function bar() {
  doSomething()




}  // ← also flagged before closing brace
```

### Not flagged
```gosu
function foo() {
  doSomething()

  doSomethingElse()  // single blank line between statements - fine
}
```

</details>
<details>
<summary>field-order details</summary>

Enforces that field declarations appear before constructors and methods.

The conventional class layout is:

  - Static fields
  - Instance fields
  - Constructors
  - Methods

A field (static or instance) is out of order when its source line is greater than the
earliest constructor or method line in the class; property getters and setters count as methods.
By default one violation per class summarizes all such fields;
`field-order:collapseViolations=false` reports each.

</details>
<details>
<summary>file-header details</summary>

Checks that every source file has a comment header containing a required text.

The header is every comment that comes before the file's first declaration, wherever the
`package` and `uses` statements sit among them: above them, between them or after
them. A block comment attached to the first declaration (even across a blank line) is that
class's documentation and does not count, so put a `package` or `uses` statement
after a block header; `//` lines there do count. A comment inside the class body does not
count either.

Two required config keys:

  - `contains` - the comment must include this substring (e.g. `"Copyright"`); the
      match is case-sensitive and sees the comment as written, delimiters included
  - `commentStyle` - `"single"` for `//` lines (a run of adjacent `//`
      lines is one comment), or `"multi"` for block comments

Example: `--rule-config file-header:contains=Copyright,commentStyle=single`

This rule is opt-in because the required header text is project-specific.
If either config key is missing or blank, a one-time warning is logged and
the rule skips all processing.

</details>
<details>
<summary>foreach-index-math examples</summary>

Flags manual counter variables declared before a for-each loop and incremented inside it.

Gosu's `for (item in collection index i)` syntax provides a built-in,
zero-based index variable. Maintaining a separate counter is redundant boilerplate
that can drift from the real index if `continue` or other control flow is used,
and it signals unfamiliarity with the language.

Only a counter that is the real index is reported: it steps by exactly 1, no
`continue` of the loop runs before the increment, and it is not declared outside a
loop that encloses the for-each (that counter keeps counting across the outer rounds). A counter
incremented before its first use (so 1-based) is reported too, with a note that `index`
starts at 0.

```gosu
// BAD - manually tracking an index that Gosu's `index` clause provides for free
var counter = 0
for (item in items) {
    print(counter + ": " + item)
    counter++
}

// GOOD - use the built-in index clause
for (item in items index i) {
    print(i + ": " + item)
}
```

The rule does NOT flag the counter if it is referenced outside the loop body,
since in that case it serves a broader purpose (e.g. accumulating a total) that
the built-in `index` variable cannot replace:
```gosu
// PASS - counter used after the loop; cannot be replaced by index clause
var counter = 0
for (item in items) {
    print(counter + ": " + item)
    counter++
}
print("Total: " + counter)
```

</details>
<details>
<summary>indent-alignment examples</summary>

Flags indentation "hiccups" within function and constructor bodies.

A hiccup is a statement whose leading whitespace differs from the majority of
its siblings in the same block. The rule takes a majority vote across every
statement in the same block: the most common leading-whitespace prefix is the
"expected" indent, and any statement that deviates from it is flagged.

No particular indentation width is mandated - the rule only detects internal
inconsistency within a single block. Each nested block (inside an `if`,
`for`, `while`, etc.) is evaluated independently.

### Flagged - one statement out of alignment
```gosu
function process() {
  var a = 1
  var b = 2
      var c = 3   // VIOLATION: 6 spaces when siblings use 2
  var d = 4
}
```

### Not flagged - consistent indentation
```gosu
function process() {
  var a = 1
  var b = 2
  var c = 3
}
```

Blocks with fewer than three non-blank statements are not checked - too few
peers to establish a reliable majority. Change that with the `minStatements` config key.

</details>
<details>
<summary>long-line details</summary>

Flags source lines that exceed the configured maximum character length.

Long lines reduce readability and make side-by-side diffs harder to review.
The default limit of 150 characters is a common industry standard
that accommodates typical indentation levels while keeping content scannable.

Configuration: `--rule-config long-line:maxLength=120`

Default: 150 characters

</details>
<details>
<summary>max-file-size details</summary>

Detects source files that exceed a configurable maximum file size.

Large files are harder to test, maintain, and understand. This rule
encourages splitting large files into multiple smaller files.

Configuration: `--rule-config max-file-size:maxSizeKb=200`

Default: 200 KB

</details>
<details>
<summary>max-function-lines details</summary>

Flags functions and constructors whose source span exceeds a configurable maximum
number of lines.

Long functions are harder to understand and test. The line count is the raw
source span from the first line of the declaration to the closing brace
(inclusive), blank lines and comments included.

Configuration: `--rule-config max-function-lines:maxLines=75`

Default: 120 lines

</details>
<details>
<summary>max-lines details</summary>

Detects source files that exceed a configurable maximum number of lines.

Files with too many lines are harder to understand and maintain.
This rule encourages breaking large files into smaller, more focused modules.

Configuration: `--rule-config max-lines:maxLines=25000`

Default: 25,000 lines

</details>
<details>
<summary>max-ncss details</summary>

Detects source files that exceed a configurable number of Non-Commenting Source
Statements (NCSS) - code lines that are neither blank nor comment-only.

This is a more meaningful complement to `max-lines`: a file with 2,000 lines
of Javadoc is not the same maintenance burden as 2,000 lines of logic.  By counting
only actual code lines, this rule avoids penalizing well-documented files.

A nested block comment is one comment, and a
block-comment opener inside a string literal (for example `"/*"`) does not start one. A line
that holds code counts as code even when a comment sits beside it, such as a trailing `//`
comment. The one exception: the last line of a multi-line block comment counts as a comment even
when code follows the closing delimiter.

Configuration: `--rule-config max-ncss:maxNcss=500`

Default: 500 NCSS lines

</details>
<details>
<summary>missing-newline-at-eof examples</summary>

Flags source files that do not end with a newline character.

Most editors and POSIX tools (diff, cat, git) expect text files to end
with a newline. A missing newline causes "No newline at end of file" noise
in diffs and can confuse line-count tools.

Works for both LF (`\n`) and CRLF (`\r\n`) line endings,
since both terminate with `\n`. Empty files are not flagged.

### Flagged
```gosu
class Foo {
  function bar() : void { }
}
// ^ no newline here - file ends immediately after the closing brace
```

### Not flagged
```gosu
class Foo {
  function bar() : void { }
}
// ^ file ends with a newline after this line
```

</details>
<details>
<summary>mutable-constant examples</summary>

Flags `static var` fields whose name follows UPPER_SNAKE_CASE but are not
declared `final`. This naming convention signals the developer intended a
constant, but forgot (or intentionally omitted) the `final` modifier -
making the field mutable at runtime.

```gosu
// Noncompliant - looks like a constant but is mutable
static var MAX_RETRY : int = 3
static var BASE_RATE : BigDecimal = 5.99

// Compliant - properly declared final
static final var MAX_RETRY : int = 3

// Compliant - not UPPER_SNAKE_CASE (not pretending to be a constant)
static var retryCount : int = 0

// Compliant - not static (instance field)
var MAX_VALUE : int = 100
```

For a non-final static var with any other name, see `mutable-static-field`
(disabled by default).

</details>
<details>
<summary>nested-ternary examples</summary>

Detects ternary expressions that have another ternary expression in their
`then` or `else` branch (nested ternaries).

Nested ternaries are harder to read than equivalent `if/else` blocks.
For example:
```gosu
// BAD - hard to follow at a glance
var name = (fs != null) ? fs.Name : (gs != null) ? gs.Name : "?"

// GOOD - the intent is immediately clear
var name : String
if (fs != null) {
  name = fs.Name
} else if (gs != null) {
  name = gs.Name
} else {
  name = "?"
}
```

Wrapping the nested ternary in parentheses does not hide it:
`a ? b : (c ? d : e)` is flagged the same as `a ? b : c ? d : e`. Neither does
a type conversion the compiler inserts between the branches.

Gosu's Elvis operator `?:` is not counted. It is null-coalescing, not a branch, so
`a ?: b ?: "default"` is not a nested ternary.

Only the outer ternary in a chain is flagged; the rule does not double-flag
a single nesting level. Each additional nesting level produces one extra violation.

</details>
<details>
<summary>new-in-expansion examples</summary>

Flags object allocation (`new`) inside a template interpolation expression
(`${}`).

Creating objects inside string templates hurts readability and makes
debugging harder because the allocation is buried inside the string.
Extract the `new` expression to a local variable before the template.

```gosu
// Noncompliant
var msg = "Date: ${new SimpleDateFormat("yyyy-MM-dd").format(today)}"

// Compliant
var fmt = new SimpleDateFormat("yyyy-MM-dd")
var msg = "Date: ${fmt.format(today)}"
```

</details>
<details>
<summary>override-grouping examples</summary>

Enforces that overridden methods are grouped together and not interspersed with
non-override methods.

A violation is reported when a non-override method's line number falls strictly
between the first and last override method in source order. Constructors are excluded
from the "intruder" check to avoid overlap with `constructor-order`.

A `private` function that an override calls, directly or through other private
functions of the same class, is not reported: it may sit right under the override that uses it
(stepdown layout). Public, protected and internal functions, property accessors of any
visibility, and private functions that no override reaches are still reported. A call through a
non-private function that is not an override does not extend the chain. Calls are matched by
name, so a private function that shares its name with any function of this class an override
calls is exempt too (overloads are exempt together), and only the overrides of this class count,
not those of its nested classes. When a call cannot be resolved (missing types) the function
is reported as before. Set `override-grouping:allowPrivateHelpers=false` to
report every non-override between the overrides.

`hashCode` and `equals` are conventionally placed at the bottom of a
class regardless of override grouping elsewhere, so they are excluded from the range
computation and never widen the override zone.

Compiler-generated members are ignored.

At most one violation is reported per class.

```gosu
// Noncompliant
class PetFormatter extends BaseFormatter {
  override function format(value : String) : String { return value }
  function helper() : String { return "x" }     // public, between overrides
  override function label(value : String) : String { return value }
}

// Compliant
class PetFormatter extends BaseFormatter {
  override function format(value : String) : String { return normalize(value) }
  private function normalize(value : String) : String { return value.trim() }
  override function label(value : String) : String { return value }
}
```

Config: `allowPrivateHelpers` (boolean, default `true`); on the command line
`--rule-config override-grouping:allowPrivateHelpers=false`.

</details>
<details>
<summary>package-naming examples</summary>

Detects package declarations that contain uppercase characters.

Java and Gosu convention requires package names to be all lowercase
(e.g., `com.example.util`, not `com.Example.Util`).
Uppercase letters in package names can cause confusion and portability
issues across case-sensitive and case-insensitive file systems.

### Flagged - uppercase characters in package name
```gosu
package com.Example.Util    // Noncompliant - should be com.example.util
package myApp.core          // Noncompliant - should be myapp.core
```

### Not flagged - all lowercase
```gosu
package com.example.util    // Compliant
package myapp.core          // Compliant
```

</details>
<details>
<summary>print-statement examples</summary>

Detects direct Gosu `print(...)` and `println(...)` calls.

Only a call that resolves to the built-in is reported. A bare call whose arguments fit the
built-in's single `print(Object)` always binds to the built-in, even in a class that declares
its own `print(String)` or inherits one (verified on Gosu 1.18.7: the text goes to stdout and the
own method never runs; `this.print(x)` is the call that reaches the own method). A call that
does NOT fit the built-in, such as an own `print(a, b)` or `println(int)`, resolves to the
declared function and is not reported.

```gosu
// Noncompliant
function feed(petName : String) {
  print("Feeding " + petName)
}

// Compliant
function feedAndLog(petName : String) {
  _logger.info("Feeding " + petName)
}
```

Config, for code where these calls are intended, such as a command line tool (both empty by default):

  - `allowedPackages` - comma-separated glob patterns matched against the package name
  - `allowedClasses` - comma-separated glob patterns matched against the class name,
      fully-qualified or simple. Classes nested in an allowed class, named or anonymous, are
      allowed too. A program is allowed by its file name.

A `*` matches any text, but the dot before it is literal: `petstore.cli.*` covers
subpackages only, and `petstore.cli*` covers `petstore.cli` as well.

</details>
<details>
<summary>property-getter-parens examples</summary>

Flags explicit property getters written without parentheses, `property get Name : T { ... }`, and asks for the equivalent `property get Name() : T { ... }`.

Both forms compile to the same property, but Gosu does not keep the body of the
paren-less form in its syntax tree. Lint rules, the `complexity` metrics, and the
dependency graph used by `quality` cannot see inside it, so a bug or a complex branch
in such a getter goes unreported. With parentheses the body is a normal function body that
every check inspects.

Disabled by default, because both forms are valid Gosu. Enable it with
`--enable-rules property-getter-parens` in codebases that rely on gslint as a check.

### Examples
```gosu
// Flagged - the body is invisible to static analysis
property get DisplayName : String {
  return _first + " " + _last
}

// Not flagged - same getter with parentheses
property get DisplayName() : String {
  return _first + " " + _last
}

// Not flagged - no body to inspect
var _name : String as Name
abstract property get Code : String
```

Also not flagged: getters declared in an interface (they have no body), setters (a
setter always has parentheses), and getters carrying
`@SuppressWarnings("gslint:property-getter-parens")`.

</details>
<details>
<summary>property-vs-method examples</summary>

Detects trivial properties that simply wrap a backing field with no added logic.

A property whose getter returns a backing field and whose setter assigns to it
with no validation, transformation, or access-control logic adds no value beyond
the field itself. The backing field could be exposed as public, or Gosu's
`var _x : T as X` shorthand could be used, which creates the property.
A getter without a setter is flagged too; use `var _x : T as readonly X` for it. The boilerplate obscures intent and doubles the maintenance surface.

### Flagged - Trivial property wrapper
```gosu
// BAD - auto-property getter, trivial setter
property get Name : String {
  return _name
}
property set Name(v : String) {
  _name = v
}

// GOOD - use Gosu shorthand instead
var _name : String as Name = "default"
```

### Not flagged - Property with logic
```gosu
property get DisplayName : String {
  return _name.toUpperCase()  // has transformation
}
property set Name(v : String) {
  _name = v.trim()            // has validation/transformation
}
```

Not flagged either: a setter that is less visible than its getter (a `private` setter on
a public property), getters that return another property instead of a backing field,
and `override` getters (they implement an inherited contract, and the shorthand
cannot be marked `override`).

</details>
<details>
<summary>redundant-cast examples</summary>

Flags a cast that cannot change anything: `x as T` where `x` already has exactly
the type `T`, or where `x` has a subtype of `T` and the result goes somewhere
whose type is already decided.

A cast earns its place when it narrows (`o as String` from an `Object`), converts
(`n as String` from an `int`) or boxes. A cast to the type the value already has
(`s as String`) does nothing and suggests a conversion is happening when it is not.

Casting to a supertype is only flagged where the result type is already fixed: a
`return`, an assignment to an existing variable or field, or a `var` with a declared
type. Elsewhere such a cast can matter, so it is left alone:

  - as a call argument it can choose which overload runs (`describe(list as Object)`);
  - in `var v = list as List<String>` it decides the type of `v`;
  - as a receiver, `(list as List<String>).size()` views the object through that type,
      which also decides which enhancement methods are visible.

Casts of number literals (`1.0 as float`), narrowing, conversions, boxing and unboxing,
`null as T`, and casts involving an unresolved type are not flagged.

Based on the Gosu compiler warning `MSG_UNNECESSARY_COERCION`, which is normally only
visible in an IDE. The compiler warns on every cast to an assignable type; this rule keeps the
ones that cannot change behavior.

```gosu
// Noncompliant
function name(s : String) : String {
  return s as String                    // already a String
}
function items(list : ArrayList<String>) : List<String> {
  return list as List<String>           // the return type already says List
}

// Compliant
function asString(o : Object) : String {
  return o as String                    // narrowing: a real cast
}
function pick(list : ArrayList<String>) : String {
  return describe(list as Object)       // chooses the describe(Object) overload
}
```

</details>
<details>
<summary>regex-simplifiable examples</summary>

Flags `str.matches()` and `str.replaceAll()` calls where a plain `String` method
says the same thing more clearly and, for `replaceAll`, more safely.

  - `s.matches("literal")` (no metacharacters): use `"literal".equals(s)`.
  - `s.replaceAll(pattern, text)` with no metacharacters in the pattern: use
      `replace()`. The replacement must be a literal without `$` or `\`, which
      `replaceAll` treats specially.

`matches("abc.*")`, `matches(".*abc.*")` and `matches(".*abc")` are not
reported: `.` does not match a line break, so `startsWith`, `contains` and
`endsWith` can give a different result. `split()`, `replaceFirst()` and anchored
patterns such as `"^hello$"` are not checked.

```gosu
// Noncompliant
s.matches("hello")
s.replaceAll("hello", "world")

// Compliant
s.matches("[0-9]+")              // real regex
s.matches(".*foo.*")             // not the same as contains("foo")
s.replaceAll("-", "$0")          // "$0" is a group reference
s.replaceAll(".", "x")           // "." is a metacharacter
```

</details>
<details>
<summary>stack-trace-in-template examples</summary>

Flags references to `Throwable.getStackTrace()` or its property-style alias
`.StackTrace` inside a string-template interpolation (`${}`).

`getStackTrace()` returns `StackTraceElement[]`. Inserted into
`${}`, the array stringifies to something like
`[Ljava.lang.StackTraceElement;@1a2b3c` - it looks like real output but
conveys nothing. The fix is to pass the exception to the logger as a second
argument so the framework formats the trace.

```gosu
// Noncompliant
log.error("Oh no, ${ex.StackTrace}")          // property sugar
log.error("Oh no, ${ex.getStackTrace()}")     // explicit call

// Compliant
log.error("Oh no", ex)                        // logger formats the trace
```

</details>
<details>
<summary>string-plus-in-expansion examples</summary>

Flags string concatenation (`+`) inside a template interpolation expression
(`${}`) when one operand is a string literal.

Gosu string templates (`"Hello ${expr}"`) already handle interpolation.
Embedding a `+` concatenation inside `${}` where one side is a literal
is redundant - the literal can be moved outside the braces or inlined as a separate
interpolation segment, making the template cleaner and more readable.

```gosu
// BAD
var msg = "Result: ${"prefix_" + value}"

// Better
var msg = "Result: prefix_${value}"
```

</details>
<details>
<summary>this-consistency examples</summary>

Flags inconsistent use of the `this.` qualifier on member access within a class.

A class should use either `this.field` / `this.method()` throughout, or
bare `field` / `method()` throughout. Mixing the two styles within the same
class is a violation. The rule takes a majority vote across all instance methods (constructors
are not counted): accesses that use the minority style are flagged.

### Flagged - majority is bare, minority is this-qualified
```gosu
class Example {
  var _name : String
  var _value : int

  function setName(n : String) { _name = n }       // bare (majority)
  function setValue(v : int)   { this._value = v } // VIOLATION: this-qualified minority
}
```

### Not flagged - consistent bare style
```gosu
class Example {
  var _name : String
  function setName(n : String) { _name = n }
  function getName() : String  { return _name }
}
```

### Not flagged - consistent this-qualified style
```gosu
class Example {
  var _name : String
  function setName(n : String) { this._name = n }
  function getName() : String  { return this._name }
}
```

Static fields and static methods are not part of the vote, and a bare read of one is never counted
as the bare style, nor is anything written inside an anonymous class. Static methods and constructors are excluded from analysis. Constructors frequently
need `this.` to disambiguate field names from parameter names, so including them
would skew the majority vote. A tie (equal number of this-qualified and bare accesses)
is not flagged.

</details>
<details>
<summary>undocumented-complex-function details</summary>

Flags functions that exceed a cyclomatic complexity threshold AND lack adequate documentation.

A function can be complex without being a maintenance risk if it is thoroughly documented.
This rule surfaces the intersection of high complexity AND poor documentation - the combination
most likely to slow down future reviewers or introduce bugs during modification.

A function's documentation level comes from the comments it owns. The nearest documentation block
above it counts: `full` when it has a `@param` or `@return` tag, else `block`.
A `//` line between that block and the function does not break the link, and a documentation
block on the declaration's own line counts too. Without a documentation block, the nearest plain
block comment, or the run of `//` lines directly above, gives `inline` (or `block`
when the run names a ticket such as `PROJ-123`). A star banner or an empty comment is a plain
comment, not documentation.

Default thresholds: `minScore=10` (cyclomatic), `minDocLevel=block`
(a plain block-doc comment without structured @param/@return tags is acceptable).

Configuration via `--rule-config undocumented-complex-function:minScore=N,minDocLevel=X`:

  - `minScore` (int) - minimum cyclomatic score to require documentation
  - `minDocLevel` (none|inline|block|full) - minimum acceptable documentation level

</details>
<details>
<summary>void-in-string-template examples</summary>

Flags calls inside a string-template interpolation (`${}`) whose return type
is `void`.

The interpolation operator requires an expression that yields a value. A
`void`-returning call inserted into `${}` runs for its side effect but
contributes nothing to the rendered string, so the resulting log line or message
silently drops whatever the developer expected to appear. This is especially
dangerous around `ex.printStackTrace()`, where the trace ends up on
`stderr` divorced from the log line that was meant to reference it.

```gosu
// Noncompliant
log.error("Oh no, ${ex.printStackTrace()}")    // printStackTrace returns void
print("Cleared: ${list.clear()}")              // clear() returns void

// Compliant
log.error("Oh no", ex)                         // pass throwable as logger argument
list.clear()
print("Cleared")
```

</details>

### vendor

| Token | Detects |
|-------|---------|
| `cls01g-public-primitive-field` | Flags public primitive fields; prefer private fields with public getter/setter. |
| `cls01g-public-reference-field` | Flags public reference fields; prefer private fields with public getter/setter. |
| `cls01g-readonly-array` | Flags array properties without a copy-on-return to prevent external modification. |
| `cls01g-readonly-reference` | Flags reference properties without defensive copying to prevent external modification. |
| `err01g-throw-generic` | Flags throwing generic 'Exception' instead of a specific exception type. |
| `err01g-throw-string` | Flags throwing non-exception objects (strings, primitives) instead of exceptions. |
| `err03g-sensitive-exception-exposure` | Flags catch blocks that expose raw exception data or preserve sensitive causes. |
| `inj00g-string-query` | Flags SQL queries built with string concatenation or interpolation; use PreparedStatement with ? placeholders. |
| `res00g-close-not-in-finally` | Flags resource close statements not in a 'finally' block or 'using' statement. |
| `res00g-not-in-using` | Flags closeable resources not used in a 'using' statement. |
| `res00g-unsafe-close-in-finally` | Flags close() calls in a finally block that are not inside a nested try-catch, so a thrown exception skips the remaining cleanup. |
| `ser00g-unsafe-deserialization` | Flags ObjectInputStream.readObject() calls that lack an ObjectInputFilter allowlist, enabling gadget-chain RCE. |

<details>
<summary>cls01g-public-primitive-field examples</summary>

Detects public primitive fields that directly expose data without encapsulation.

CLS01-G guideline requires that primitive fields be private and exposed
only through property accessors, protecting against uncontrolled mutation.

### Flagged - public primitive field
```gosu
public var total : int      // Noncompliant - direct mutation possible
public var active : boolean // Noncompliant
```

### Not flagged - final primitive
```gosu
public static final var MAX_ITEMS : int = 3  // OK - a constant cannot be changed by callers
public final var limit : int = 10            // OK - a final primitive cannot be changed either
```

### Not flagged - private field with property accessor
```gosu
private var _total : int as readonly Total   // OK
```

### Not flagged - reference type field (different rule concern)
```gosu
public var Name : String  // Separate rule; this rule only flags primitives
```

</details>
<details>
<summary>cls01g-public-reference-field examples</summary>

Detects public reference-type fields (mutable by any caller).

CLS01-G guideline requires that reference fields be private and exposed
only through carefully designed property accessors. Even a `final`
reference field allows callers to mutate the referenced object's state.

### Flagged - public reference field (non-final)
```gosu
public var owner : Object     // Noncompliant - both reference and object are mutable
```

### Flagged - public final reference field
```gosu
public final var config : Object  // Noncompliant - final prevents reassignment but not mutation
```

### Not flagged - private reference field with property accessor
```gosu
private var _owner : Object as Owner   // OK
```

### Not flagged - primitive field (different rule concern)
```gosu
public var count : int  // Separate rule; this rule only flags reference types
```

A `final` field of an immutable type (String, the boxed primitives, BigDecimal, BigInteger, the
java.time value types, UUID, URI, enums) is not reported, so `public static final var GREETING : String`
is fine. A non-final public field stays reported whatever its type. List more value types with
`--rule-config cls01g-public-reference-field:immutableTypes=com.example.Money`.

</details>
<details>
<summary>cls01g-readonly-array examples</summary>

Detects readonly array properties that expose always-mutable array types.

CLS01-G guideline requires that array properties return defensive copies
instead of direct array references. Arrays are always mutable: their elements
can be written to regardless of the `final` or `readonly` modifiers.

### Flagged - readonly array property
```gosu
private final var _rgb : String[] as readonly RGB    // Noncompliant
private var _flags : int[] as readonly Flags         // Noncompliant
```

### Not flagged - private array field without property (no external exposure)
```gosu
private final var _rgb : String[]  // OK - not exposed as property
```

### Not flagged - writable array property (caller can reassign, different concern)
```gosu
private var _tags : String[] as Tags  // Different issue; caller can reassign
```

### Not flagged - readonly reference property, non-array (covered by separate rule)
```gosu
private var _manager : Object as readonly Manager  // Separate rule
```

### Not flagged - property with an explicit getter body
```gosu
property get Tags : String[] {  // OK - the getter decides what callers get
  return _tags.copyOf(_tags.length)
}
```

</details>
<details>
<summary>cls01g-readonly-reference examples</summary>

Detects readonly properties that expose mutable reference types.

CLS01-G guideline requires that readonly properties on mutable reference
types return defensive copies instead of direct references. The `readonly`
keyword only prevents the property reference from being reassigned through the
property; it does NOT prevent callers from mutating the referenced object itself.

### Flagged - readonly reference property (non-array, non-String)
```gosu
private final var _manager : Object as readonly Manager  // Noncompliant
private var _context : Config as readonly Context        // Noncompliant
```

### Not flagged - readonly String property (String is immutable)
```gosu
private var _label : String as readonly Label    // OK - String cannot be mutated
```

### Not flagged - readonly primitive property
```gosu
private var _count : int as readonly Count  // OK - primitive cannot be mutated externally
```

### Not flagged - writable property (different concern)
```gosu
private var _item : Object as Item  // Caller can reassign, intentional
```

### Not flagged - readonly array property (covered by separate rule)
```gosu
private var _tags : String[] as readonly Tags  // Separate rule
```

### Not flagged - property with an explicit getter body
```gosu
property get Items : List<String> {  // OK - the getter decides what callers get
  return new ArrayList<String>(_items)
}
```

A property whose type is immutable (String, the boxed primitives, BigDecimal, BigInteger, the
java.time value types, UUID, URI, enums) is not reported: there is nothing for callers to mutate. List
more value types with `--rule-config cls01g-readonly-reference:immutableTypes=com.example.Money,com.example.Sku`
(the exact type or a subtype).

</details>
<details>
<summary>err01g-throw-generic examples</summary>

Detects methods throwing generic exception classes that obscure the actual error.

ERR01-G guideline requires throwing specific exceptions instead of
superclasses like `RuntimeException`, `Exception`, `Throwable`,
or `Error`. Generic exceptions prevent callers from catching and handling
specific error conditions, making error diagnosis and recovery difficult.

Matching is by resolved type identity against the exact FQN, not a name match and
not a subtype check - a domain exception that extends `RuntimeException` (the
normal pattern) is not flagged; only a direct `throw new RuntimeException(...)`
(or `Exception`/`Throwable`/`Error`) is.

### Flagged - generic exception thrown
```gosu
if (s == null) throw new RuntimeException("Null String")  // Noncompliant
if (x < 0) throw new Exception("Invalid value")          // Noncompliant
throw new Throwable("Something failed")                   // Noncompliant
```

### Not flagged - specific exception thrown
```gosu
if (s == null) throw new NullPointerException()           // Compliant
if (x < 0) throw new IllegalArgumentException("Invalid") // Compliant
```

</details>
<details>
<summary>err01g-throw-string examples</summary>

Detects methods throwing non-exception objects: a string literal, a concatenation or template, any
String-typed expression, or a primitive. An expression whose type did not resolve is not reported.

ERR01-G guideline forbids throwing non-exception objects. When a string
is thrown in Gosu, it is implicitly coerced and arrives as a `gw.lang.parser.EvaluationException`
with the string as the message (verified on Gosu 1.18.7). This prevents specific exception catching
and violates the principle of throwing specific, typed exceptions.

### Flagged - non-exception thrown
```gosu
if (user.Age < 21) {
  throw "User is not allowed in the bar"    // Noncompliant - arrives as an EvaluationException
}
```

### Not flagged - typed exception thrown
```gosu
if (user.Age < 21) {
  throw new IllegalArgumentException("User is not allowed in the bar")  // Compliant
}
```

</details>
<details>
<summary>err03g-sensitive-exception-exposure examples</summary>

Flags catch blocks that expose raw exception details or preserve sensitive causes.

ERR03-G is about keeping internal diagnostics internal. Catch blocks should log full
details to restricted logs, but catch blocks should not print directly to stdout/stderr and
should not preserve sensitive causes such as file-system, SQL, or resource lookup failures.

```gosu
try {
  openFile(path)
} catch (e : FileNotFoundException) {
  print(e.getMessage())                                // Noncompliant
  throw new IOException("Unable to retrieve file", e)  // Noncompliant
}

try {
  openFile(path)
} catch (e : IOException) {
  log.error("open failed", e)
  throw new IllegalArgumentException("Invalid file")   // Compliant
}
```

Current detection focuses on high-signal patterns:

  - `printStackTrace()` in a catch block
  - `print`/`println`/console output in a catch block
  - Direct rethrow of sensitive exception types
  - Wrapping sensitive exception types while preserving the original cause

The sensitive types for the last two are `FileNotFoundException`, `SQLException`,
`BindException`, `MissingResourceException`, `OutOfMemoryError` and their
subtypes. A general `IOException` is not one of them.

</details>
<details>
<summary>inj00g-string-query examples</summary>

Flags SQL queries constructed via string concatenation or interpolation,
which allows SQL injection attacks.

INJ00-G requires parameterized queries (`PreparedStatement`) so that
user-supplied input is always treated as data, never as SQL syntax. Embedding
input directly into a query string via `+` or `${...}` gives
attackers the ability to alter query logic and bypass security checks. This
applies both to `execute*` calls on a `Statement` and to
`prepareStatement`/`prepareCall` calls on a `Connection` -
the injection occurs at prepare time in the latter case.

Only concatenation or interpolation written directly in the argument of `execute`,
`executeQuery`, `executeUpdate`, `addBatch`, `prepareStatement` or `prepareCall` is
detected. SQL built in a variable first, with `concat()` or with a `StringBuilder`
is not.

A call on a `dynamic` receiver is always checked. On an unresolved receiver it is flagged
only when a string literal in it contains a SQL keyword, unless
`treatUnresolvedAsDynamic=true` (default `false`).

A `+` whose operands are all fixed at compile time (string, number and boolean
literals, a `static final` constant, a local written once with a literal) builds no
query from input and is not reported.

```gosu
// Noncompliant - concatenation in executeQuery
var rs = stmt.executeQuery("SELECT * FROM users WHERE name='" + username + "'")

// Noncompliant - interpolation in executeQuery
var rs = stmt.executeQuery("SELECT * FROM users WHERE name='${username}'")

// Noncompliant - concatenation in prepareStatement (injection at prepare time)
var ps = conn.prepareStatement("SELECT * FROM users WHERE name='" + username + "'")

// Compliant - constant parts joined with +; nothing from the caller
var ps2 = conn.prepareStatement("SELECT * FROM " + TABLE + " WHERE id=?")

// Compliant - literal SQL with ? placeholders; user input via typed setter
var ps = conn.prepareStatement("SELECT * FROM users WHERE name=?")
ps.setString(1, username)
var rs = ps.executeQuery()
```

</details>
<details>
<summary>res00g-close-not-in-finally examples</summary>

Detects `close()` calls inside a `try` body that has no `finally` block.

RES00-G guideline requires that resource cleanup be performed in a `finally`
block (or a Gosu `using` statement) so that `close()` is guaranteed to
execute even when an exception is thrown in the `try` body. A `close()`
placed directly in the `try` body is silently skipped if any preceding statement
throws, leaving the resource open.

### Flagged
```gosu
try {
  stream.write(data)
  stream.close()      // skipped if write() throws
} catch (Exception e) { ... }
```

### Not flagged - close() in finally
```gosu
try {
  stream.write(data)
} catch (Exception e) { ... }
finally {
  stream.close()      // always executes
}
```

### Not flagged - an inner try-finally inside an outer try-catch
```gosu
try {
  var input = new FileInputStream(path)
  try { return input.read() } finally { input.close() }   // closed in the inner finally
} catch (e : IOException) { return -1 }
```
A `close()` counts for an outer try only when it is in that try's own body: one inside a nested
try's `finally`, a `using` statement or a lambda does not. A `close()` in the body
of a nested try that has no finally still counts. Only receivers that resolve to
`AutoCloseable` or `Closeable` are counted.

### Not flagged - using statement
```gosu
using (var stream = new FileOutputStream(path)) {
  stream.write(data)  // closed automatically
}
```

</details>
<details>
<summary>res00g-not-in-using examples</summary>

Flags closeable resources held in local variables but not managed by a `using` statement
(guideline RES00-G). This is a policy rule: closing by hand in a `finally` is still flagged.

Checked types and their subtypes: file, buffered, print, reader/writer bridge, GZIP and ZIP
streams, `RandomAccessFile`, `ZipFile`, `Socket`, `ServerSocket`,
`DatagramSocket`, `FileChannel`, `DirectoryStream`, `Connection`,
`Statement`, `PreparedStatement`, `CallableStatement` and `ResultSet`.

Both `using` forms count, including `using (r)` for an existing local. Not reported:
a resource handed on by a later statement of the same block (`return r`, or storing it in a
field of this object) with no other exit or reassignment in between, unresolved types, and resources the function does not own - servlet request and response bodies
(`resp.Writer`, `req.getReader()`), `System.in/out/err`, `Console.writer()`,
and streams wrapping one of these. Add more with
`--rule-config res00g-not-in-using:extraOwnedSources=com.example.Pool#borrowConnection`
(comma-separated `TypeFqn#member`; subtypes of the receiver count).

```gosu
var reader = new BufferedReader(new FileReader(path))  // not in a using block
reader.readLine()
```

```gosu
using (var reader = new BufferedReader(new FileReader(path))) {
  reader.readLine()
}

var r = new FileReader(path)
using (r) {
  r.read()
}

var out = response.Writer   // the servlet container closes it
out.print(html)
```

</details>
<details>
<summary>res00g-unsafe-close-in-finally examples</summary>

Detects close() calls in finally blocks that are not wrapped in their own try-catch.

Each `close()` in a finally block should sit inside its own nested try-catch. A finally
block with a `close()` that is NOT inside the body of a nested try that has a
`catch` is flagged as unsafe, even
when another `close()` in the same block is protected.

If an unprotected `close()` throws, the exception replaces any error from the
`try` body and the remaining `close()` calls are skipped, leaking those resources.
Only receivers that resolve to `AutoCloseable` or `Closeable` are counted.

### Flagged
```gosu
var conn : Connection = null
var stmt : Statement = null
try {
  conn = getConn()
  stmt = conn.createStatement()
  process(stmt)
} finally {
  stmt?.close()    // a throw here skips conn.close()
  conn?.close()
}
```

### Not flagged
```gosu
} finally {
  try { stmt?.close() } catch (e : SQLException) { LOG.warn("close failed", e) }
  try { conn?.close() } catch (e : SQLException) { LOG.warn("close failed", e) }
}
```

</details>
<details>
<summary>ser00g-unsafe-deserialization examples</summary>

Flags deserialization of untrusted data via `ObjectInputStream.readObject()` or
`readUnshared()` when no `ObjectInputFilter` is installed on the stream. The filter
must be set on the same stream in the same function, or, for a field, anywhere in the class.

SER00-G prohibits deserializing data from untrusted sources. Deserialization
reconstructs arbitrary class instances from bytes, allowing attackers to exploit
"gadget chains" in classes already on the JVM classpath and achieve remote code
execution (RCE) or denial-of-service (DoS). If deserialization is unavoidable,
an allowlist filter must be applied via `ObjectInputStream.setObjectInputFilter()`
so that only known-safe classes can be instantiated.

```gosu
// Noncompliant - no filter applied before readObject()
function deserialize(bytes : byte[]) : Object {
  return new ObjectInputStream(new ByteArrayInputStream(bytes)).readObject()
}

// Compliant - allowlist filter restricts which classes can be deserialized
function deserializeSafe(stream : InputStream) : Object {
  var ois = new ObjectInputStream(stream)
  ois.setObjectInputFilter(new MyAllowlistFilter())
  return ois.readObject()
}
```

</details>
<!-- END:rules -->
