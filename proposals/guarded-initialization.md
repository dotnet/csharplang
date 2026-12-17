# Guarded initialization

Champion issue: <https://github.com/dotnet/csharplang/issues/10443>

## Summary

Allow `when (condition)` to guard one *initialization operation*. When the condition is false, the operation is skipped. A guard can precede an assignment in an object initializer or `with` expression, a collection initializer or collection expression element, or an entire nested object or collection initializer.

```cs
var settings = new ConnectionSettings { when (port is int p) Port = p };
var byName = new Dictionary<string, int>
{
    ["http"] = 80,
    when (useHttps) ["https"] = 443,
};

var request = new HttpRequestMessage
{
    when (test) Headers = { ConnectionClose = true, ExpectContinue = false },
};

var namedPorts = new Dictionary<string, int>
{
    { "http", 80 },
    when (useHttps) { "https", 443 },
};

int[] allPorts = [80, when (useHttps) 443, when (useFallbacks) .. fallbacks];

var backup = settings with
{
    Host = backupHost,
    when (backupPort is int p) Port = p,
};
```

## Motivation

Today, there is no way to conditionally call an `init` accessor. This poses a problem when you want to preserve the property's default value when you have nothing to override with. There are generally two workarounds.

### Workaround 1: Bake in a copy of the default value logic

One approach that only works in certain scenarios is to assume what you think the property's default value is going to be, and redundantly assign that value to it as a fallback. This is not generally possible when the property may be dynamically initialized through calls to code that aren't accessible at the point of object construction:

```cs
// Today
static ConnectionSettings ConnectToday(string? host) => new()
{
    Host = host ?? Environment.GetEnvironmentVariable("SERVICE_HOST") ?? "localhost",
};

// With a guard
static ConnectionSettings Connect(string? host) => new()
{
    when (host is not null) Host = host,
};

record ConnectionSettings
{
    public string Host { get; init; } = Environment.GetEnvironmentVariable("SERVICE_HOST") ?? "localhost";
    public int Port { get; init; } = 443;
}
```

When a query parameter is missing, the [ASP.NET Core request delegate generator](https://github.com/dotnet/aspnetcore/issues/52881#issuecomment-1868091835) can't in general determine the corresponding property's default value at compile time. One caller's [workaround](https://github.com/dotnet/aspnetcore/issues/52881#issuecomment-2669936256) was to move the defaults into constructor parameters so the binder could use them.

### Workaround 2: bypass the language with unsafe code

The other approach is to use unsafe code such as `UnsafeAccessor` or reflection to invoke the `init` accessor post-construction. This is the approach taken by the source generators such as [System.Text.Json](https://github.com/dotnet/runtime/pull/124650), [PolyType](https://github.com/eiriktsarpalis/PolyType/blob/e508666df55dd52ead807ec532bdaacd1a329c86/tests/PolyType.SourceGenerator.UnitTests/Snapshots/net10.0-Release/ClassWithInitProperties/PolyType.SourceGenerator.TypeShapeProvider.Config.g.cs.txt#L72), and [MessagePack](https://github.com/MessagePack-CSharp/MessagePack-CSharp/pull/1369#issuecomment-1002726721) (see each link for discussion of this problem).

The efficient approach is `UnsafeAccessor`, which is based on an `extern`. This has the downside that anybody who is opted into the [Unsafe Evolution](unsafe-evolution.md#extern) rules who *uses* such a source generator must add `AllowUnsafeBlocks=true` to their `.csproj` because the source generator emits an `UnsafeAccessor` extern method. Reflection (cached delegates) could be used to avoid `AllowUnsafeBlocks=true`, but it comes with performance penalties such as not being able to be inlined.

The .NET configuration binding source generator faces the same choice. Its [open fix](https://github.com/dotnet/runtime/pull/131597) would call init-only setters through `UnsafeAccessor` on newer targets and use reflection on older ones. As the [binder maintainer explains](https://github.com/dotnet/runtime/pull/131597#issuecomment-5144962343), the existing object initializer can't preserve a property's non-null default when the configuration key is absent.

The need for unsafe code increases dramatically with [final initializers](final-initializers-proposal-reboot.md) because even non-`init` properties must be set before the end of the object creation expression when the final initializer runs. To achieve this with conditional assignments to those properties, the generator cannot use object creation expressions; that would run the final initializer too early. Instead, the generator must use `Activator.CreateInstance<T>()`, then do all the assignments (unsafely for the `init` properties), then do an unsafe call to the type's final initializer.

Shipping guarded initialization soon would be timely, as Unsafe Evolution gradually rolls out and more users experience having to set AllowUnsafeBlocks=true in order to use System.Text.Json source generation, and either before or at the same time as rolling out final initializers.

### Requests

The language requests below cover preserving member defaults, updating a record with `with`, and including optional collection elements. Counts are from November 22, 2026. Reactions are on the opening post unless the row links to a comment, in which case only that comment's reactions are counted. Discussion upvotes are separate from reactions. All positive reactions shown here are thumbs-up, and eyes reactions are excluded.

| Thread | Category of request | Discussion upvotes | Positive reactions | Negative reactions |
| --- | --- | ---: | ---: | ---: |
| [Conditionally set properties in object initializers](https://github.com/dotnet/csharplang/discussions/5588) | Preserving defaults during deserialization | 12 | 16 | 0 |
| [Follow-up issue for the MessagePack discussion](https://github.com/dotnet/csharplang/issues/6117) | Preserving defaults during deserialization | n/a | 1 | 0 |
| [Optional property initialization](https://github.com/dotnet/csharplang/discussions/1369) | Avoiding code duplication, preserving defaults | 1 | 1 | 0 |
| [Keep-value initialization](https://github.com/dotnet/csharplang/discussions/10263) | Preserving defaults | 1 | 0 | 0 |
| [Conditional assignments in a `with` expression](https://github.com/dotnet/csharplang/discussions/4308) | Avoiding extra record copies and redundant assignments | 1 | 0 | 6 |
| [Conditional dictionary entries](https://github.com/dotnet/csharplang/discussions/6652) | Concise syntax | 1 | 0 | 1 |
| [Conditional skip of property assignment](https://github.com/dotnet/csharplang/discussions/7413) | Avoiding code duplication | 1 | 0 | 0 |
| [Optional child controls in a Comet collection initializer](https://github.com/dotnet/csharplang/discussions/6540) | Concise syntax | 1 | 0 | 0 |
| [SwiftUI-style conditional views](https://github.com/dotnet/csharplang/discussions/9767) | Concise syntax | 1 | 0 | 0 |
| [Conditional collection elements and spreads (comment)](https://github.com/dotnet/csharplang/issues/5354#issuecomment-1472620045) | Concise syntax | n/a | 0 | 0 |
| [Conditional child elements in C# markup (comment)](https://github.com/dotnet/csharplang/issues/5354#issuecomment-1472708320) | Concise syntax | n/a | 2 | 1 |
| [Ignore null items or ranges in collection literals](https://github.com/dotnet/csharplang/discussions/7351) | Concise syntax | 4 | 2 | 0 |

The following product issues document the cost of the workarounds. Their reactions aren't votes for a particular language change.

| Issue | Category of request | Positive reactions | Negative reactions |
| --- | --- | ---: | ---: |
| [System.Text.Json overwrites missing properties](https://github.com/dotnet/runtime/issues/84484) | Preserving defaults during deserialization | 6 | 0 |
| [Configuration binding generator ignores init-only properties](https://github.com/dotnet/runtime/issues/107856) | Binding init-only properties | 4 | 0 |
| [Minimal API query binding doesn't use property defaults](https://github.com/dotnet/aspnetcore/issues/52881) | Preserving defaults during binding | 8 | 0 |
| [Proposed ASP.NET Core form binder leaves absent members alone](https://github.com/dotnet/aspnetcore/issues/70365) | Preserving defaults during binding | 1 | 0 |
| [Generated System.Text.Json extern fails under the updated memory-safety rules](https://github.com/dotnet/runtime/issues/133592) | Compatibility with unsafe evolution | 2 | 0 |
| [Blazor WebAssembly AOT failure when deserializing an init-only property](https://github.com/dotnet/runtime/issues/137604) | Compatibility with ahead-of-time compilation | 0 | 0 |

### Other languages

Dart's [`if` element](https://dart.dev/language/collections#if-element) puts the condition directly before an element or spread: `[80, if (secure) 443, if (useFallbacks) ...fallbacks]`. F# uses a similar prefix in a [list expression](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/lists#creating-and-initializing-lists): `[80; if secure then 443]`. In both examples, a false condition leaves the element out of the list.

## Detailed design

In `when (condition) operation`, the condition is a boolean expression evaluated once. On the true path, the operation proceeds as written. On the false path, the operation is not evaluated. Evaluation continues with the next operation at the same nesting level.

We chose `when` because it already marks a guard on a `catch` clause or a switch arm. Here it guards one initializer operation. By contrast, `if` suggests a standalone statement with a body and an optional `else`, possibly containing multiple operations.

A guarded assignment does not satisfy the obligation to initialize a [required member](csharp-11.0/required-members.md). Nullability and definite assignment are analyzed the same way as for any other conditional assignment to the member.

### Member and indexer assignments

For a field or property, a false condition skips both the value expression and the assignment, including any `set` or `init` accessor. For an indexer it also skips the index arguments:

```cs
static Dictionary<string, Action> CreateCommandTable(Action build, Action test, Command? plugin) =>
    new(StringComparer.OrdinalIgnoreCase)
    {
        ["build"] = build,
        ["test"] = test,
        when (plugin is not null) [plugin.Name] = plugin.Run,
    };

record Command(string Name, Action Run);
```

When `null` is passed to the `plugin` parameter, the command table still dispatches `build` and `test`. Neither `plugin.Name` nor `plugin.Run` is read.

### `with` expressions

In a `with` expression ([§12.10 With expressions](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/expressions.md#1210-with-expressions)), the guard controls an update to the copy:

```cs
static ConnectionSettings ForwardTo(ConnectionSettings current, string host, int? port) =>
    current with
    {
        Host = host,
        when (port is int p) Port = p,
    };
```

The record is cloned and `Host` is set before the guard is tested. When no port is supplied, the copy uses the destination host but keeps the original port without calling its `init` accessor.

Guarded property assignments aren't supported in `new { ... }` ([§12.8.17.3 Anonymous object creation expressions](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/expressions.md#128173-anonymous-object-creation-expressions)). Each property would need an unconditional assignment to supply its value when the guard is false, so it's simpler to use a conditional expression in that assignment, as in `new { Port = test ? 8443 : 443 }`.

### Collection initializer items

Each collection initializer item represents one `Add` call. A guard goes before the expression in a plain item or before the opening brace in a braced item. The braces enclose the arguments to one call, not a group of items:

```cs
static List<int> PortList(bool useHttps) =>
    new List<int> { 80, when (useHttps) 443 };

static Dictionary<string, int> NamedPorts(bool test, Func<string> getName, Func<int> getPort) =>
    new() { { "https", 443 }, when (test) { getName(), getPort() } };
```

When `test` is false, `NamedPorts` calls neither `getName()` nor `getPort()` and makes no `Add` call for that entry.

### Collection expression elements and spreads

Both cases can be written with conditional spreads today. To include a single test port, write `.. test ? new[] { 8443 } : []`. To include a sequence of fallback ports, write `.. useFallbacks ? getFallbacks() : []`. The [Roslyn collection expression code fix](https://github.com/dotnet/roslyn/pull/69280) uses a conditional spread when converting a conditional `Add` call. With guards, the condition goes directly on the element or spread:

```cs
static int[] PortArray(bool test, bool useFallbacks, Func<IEnumerable<int>> getFallbacks) =>
    [443, when (test) 8443, 80, when (useFallbacks) .. getFallbacks()];
```

A skipped element contributes no slot to the result. When `useFallbacks` is false, `getFallbacks()` isn't called and nothing is counted or enumerated for that spread. The conditions are evaluated in source order. A spread whose condition is true may still be enumerated after a later element has been evaluated, under the usual [collection expression evaluation rules](csharp-12.0/collection-expressions.md#construction).

Guarded elements and spreads participate in conversions and type inference just like unguarded ones.

### Variables declared in the condition

Just as a variable declared in one initializer value can be used in the next, a pattern variable or `out` variable declared in a `when` guard is in scope in the guarded value and in every subsequent operation, including later guards. This applies equally to object initializers and `with` expressions, including `with` expressions on anonymous types. For example:

```cs
static ConnectionSettings ReadEndpoint(string address) => new()
{
    when (Uri.TryCreate(address, UriKind.Absolute, out var uri)) Host = uri.Host,
    when (uri is { Port: > 0 }) Port = uri.Port,
};
```

`TryCreate` always assigns its `out` argument. The first assignment sees a non-null `uri`. A later initializer can read `uri` on either path, but the second guard must account for the possibility that parsing failed. A pattern variable introduced by `when (candidate is Uri uri)` would likewise be in scope afterward, but a failed match would leave it unassigned.

For an indexer assignment, a variable declared in its own guard is in scope in the value but not in the index arguments. Later operations can use the variable in their index arguments as well. The same scope rule applies to nested initializers, collection initializer items, and collection expression elements and spreads. The scope ends with the enclosing initializer or collection expression.

### Compound assignments

Conditional initialization can ship independently of [compound assignment in object initializers and `with` expressions](compound-assignment-in-initializer-and-with.md). If both features are adopted, `when` could guard a compound assignment wherever that assignment is otherwise allowed:

```cs
static ConnectionSettings ForwardWithOffset(ConnectionSettings current, int? port, int offset) =>
    current with
    {
        when (port is int p) Port = p,
        when (offset != 0) Port += offset,
    };
```

Any simple assignments to `Port` would still come before the compound assignments, whether guarded or not. With a nonzero offset, `+=` would read the port on the clone after any earlier assignment. A zero offset would skip the read, the addition, and the write.

### Repeated assignments to a member

An object initializer or `with` expression can contain more than one simple assignment (`=`) to a field or property if each of those assignments has a guard. The guards are tested in source order, and every assignment whose guard is true takes effect:

```cs
new Obj { A = 1, A = 2 };                      // Error CS1912.
new Obj { when (cond) A = 1, A = 2 };          // Still an unconditional overwrite
new Obj { A = 1, when (cond) A = 2 };          // No carveout for this, just write A = cond ? 2 : 1
new Obj { when (c1) A = 1, when (c2) A = 2 };  // If both are true, both assignments run.
```

An object initializer can also contain several nested initializers for the same field or property when each has a guard. When both guards below are true, both updates to `Headers` run in source order:

```cs
static HttpRequestMessage CreateRequest(bool close, bool expectContinue) => new()
{
    when (close) Headers = { ConnectionClose = true },
    when (expectContinue) Headers = { ExpectContinue = true },
};
```

A nested initializer still can't be mixed with an assignment that replaces the same field or property. Indexers aren't subject to the duplicate-member restriction.

### Nested initializers

A guard before a nested initializer applies to the entire initializer. A guard inside its braces applies only to the operation that follows it:

```cs
static HttpRequestMessage Request(bool configureHeaders, bool close) => new()
{
    when (configureHeaders) Headers =
    {
        when (close) ConnectionClose = true,
        ExpectContinue = true,
    },
};
```

When `configureHeaders` is false, `Headers` isn't read and `close` isn't tested. When only `close` is false, `ExpectContinue` is still set. A nested collection initializer can be guarded in the same position, as in `when (configureHeaders) Headers = { { "Accept", "text/plain" } }`.

### Ambiguities

Choosing `when` instead of `if` leads to a variety of ambiguous situations with a method named `when`. These seem unlikely to be hit in practice because `when` would likely be returning a bool or a time value. Grep.app searches turned up very few hits for calls to methods named `when`. To preserve existing meaning, the method could be invoked using the escaped identifier `@when` or by putting the whole expression in parentheses.

At the start of an initializer or element that can be guarded, `when` is the guard keyword only when the next token is `(`. Whitespace and comments between the two tokens make no difference. Each line below is a separate example. The comments give the existing reading first:

```cs
// Forms that would compile with a new meaning:
new List<int> { when (cond) -1 }      // Subtract 1, or add the element -1.
[when (cond) +x]                      // Addition or unary plus.
[when (cond) ^x]                      // Exclusive OR or an index from the end.
[when (cond) *p]                      // Multiplication or pointer indirection.
[when (cond) &x]                      // Bitwise AND or address-of.
[when (cond) .. items]                // A range or a guarded spread.
new List<Range> { when (cond) ..end } // A range with a start or a guarded range without one.
[when (cond) (x)]                     // Invoke a returned delegate or include x.
[when (cond) (x, y)]                  // Invoke it with two arguments or include one tuple.
[when (cond) [i]]                     // Index the call result or include the nested collection [i].
[when (cond) !(x)]                    // Invoke a null-forgiven delegate or include !x.
[when (cond) ++(x)]                   // Invoke the result of postfix ++ or prefix-increment x.
[when (cond) --(x)]                   // Invoke the result of postfix -- or prefix-decrement x.

// Forms that would stop compiling:
[when (cond) ..]                      // An open-ended range.
[when (cond)]                         // A call with no following operation.
[when (x) => default]                 // A lambda with an explicit return type named when.
```

In the first example, given a method `int when(bool value)`, the list currently gets one element regardless of `cond`. With the guard, it gets `-1` when `cond` is true and stays empty otherwise. The choice of parse doesn't depend on whether either reading type-checks.

In a collection expression, `..` immediately after the guard starts a spread and requires an operand. Write `[@when(cond) .. items]` to keep a call as the start of a range, or `[when (cond) (..end)]` to conditionally include a single range. In a collection initializer there are no spreads, so `..end` is passed to `Add` as one range.

### Expression trees

A lambda containing a guarded initialization operation cannot be converted to an expression tree. `MemberInit` and `ListInit` have no way to put a condition on a member binding or an `Add` call.

## Specification

Throughout this section, ~~strikethrough~~ indicates text being removed from the existing specification, and **bold** indicates text being added.

The baseline is [draft-v15 of the C# standard](https://github.com/dotnet/csharpstandard/tree/8a35593a4fd27abe863c0f9d77c40c3da3218133/standard).

### Grammar

In [§13.11 The try statement](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/statements.md#1311-the-try-statement), factor out the syntax shared with exception filters:

```diff
 exception_filter
+    : parenthesized_when_clause
+    ;
+
+parenthesized_when_clause
     : 'when' '(' boolean_expression ')'
     ;
```

In [§12.8.17.2.2 Object initializers](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/expressions.md#1281722-object-initializers), [§12.8.17.2.3 Collection initializers](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/expressions.md#1281723-collection-initializers), and [§12.8.25 Collection expressions](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/expressions.md#12825-collection-expressions), respectively:

```diff
 member_initializer
-    : initializer_target '=' 'ref'? initializer_value
+    : parenthesized_when_clause? initializer_target '=' 'ref'? initializer_value
     ;
```

```diff
 element_initializer
-    : non_assignment_expression
-    | '{' expression_list '}'
+    : parenthesized_when_clause? (non_assignment_expression | '{' expression_list '}')
     ;
```

```diff
 collection_element
-    : expression_element
-    | spread_element
+    : parenthesized_when_clause? (expression_element | spread_element)
     ;
```

The *member_initializer_list* in a *with_expression* uses the same *member_initializer* production. The *member_declarator* production in [§12.8.17.3 Anonymous object creation expressions](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/expressions.md#128173-anonymous-object-creation-expressions) is unchanged.

### Guarded initializers and elements

In [§12.8.17.2 Object creation expressions](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/expressions.md#128172-object-creation-expressions), a new subsection is added:

The optional *parenthesized_when_clause* of a *member_initializer*, *element_initializer*, or *collection_element* is its *guard*. In a position where a guard may begin, `when` shall be interpreted as the contextual keyword if and only if the next token is `(`. The verbatim identifier `@when` does not introduce a guard. A *collection_element* beginning with `..` after its guard is a *spread_element*.

When evaluation reaches a guarded initializer or element, its *boolean_expression* is evaluated once, before any part of the guarded operation. If the condition is true, the operation is evaluated as if the guard were absent. If the condition is false, the operation is skipped and evaluation continues with the next initializer or element, if any. An exception thrown while evaluating the guard propagates normally.

### Object and collection initializers

In §12.8.17.2.2, update the restriction on repeated member initializers:

> […] It is an error for an object initializer to include more than one member initializer for the same field or property **unless all are guarded and either all are simple assignments or all specify an *object_or_collection_initializer* as their *initializer_value***.
>
> *Note*: ~~While an object initializer is not permitted to set the same field or property more than once, there are no such restrictions for indexers.~~ **This restriction does not apply to indexers.** An object initializer may contain multiple initializer targets referring to indexers, and may even use the same indexer arguments multiple times. *end note*

> When an initializer target refers to an indexer, the arguments to the indexer shall ~~always~~ be evaluated exactly once **if the initializer is evaluated, and shall not be evaluated if it is skipped**. […]

In [§15.7.1 General (fields)](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/classes.md#1571-general), amend the required-member rule:

> The modifier `required` indicates the instance member being declared is required to be set during object initialization, which forces the instance creator to provide an initial value for the member in an object initializer at the creation site. **A guarded member initializer does not satisfy this requirement.** […]

In §12.8.17.2.3, qualify the invocation of `Add`:

> […] Otherwise, overload resolution is applied with the expression list of the element initializer as the argument list, and the collection initializer invokes the resulting method **unless the element initializer is skipped, in which case none of its arguments are evaluated**. […]

### Collection expressions

In §12.8.25, after the grammar:

> **A guarded element participates in conversions and type inference as if its guard were absent. The guard is evaluated at the element's position in left-to-right evaluation order. A skipped element contributes zero elements to the result. For a skipped spread, the operand is not evaluated and no length is obtained or elements enumerated from it.**
>
> On its own, a *collection_expression* has no type, but, rather, it is target-typed; […]

### With expressions

In [§12.10 With expressions](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/expressions.md#1210-with-expressions):

> Each *identifier* in the *member_initializer_list* shall name an accessible instance field or property of the receiver's type. A member shall not be initialized more than once **unless every initializer for it is a guarded simple assignment**. **A guard does not permit an indexer target or a nested object or collection initializer in a *with_expression*.**

> […] At run time, the receiver is evaluated once, before any member initializer expressions. **A guard is tested at the position of its member initializer in lexical order. For record class and value type receivers, the copy is made before any guard is tested.** […]

> - For an anonymous type, the member initializer expressions **that are not skipped** are evaluated in lexical order and their converted values are retained. A new instance of the same anonymous type is constructed with ~~those values for the named properties~~ **the last value so obtained for each property for which a value was supplied** and the values from the evaluated receiver for every remaining property. […]

### Scope and flow analysis

In [§7.2 Declarations](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/basic-concepts.md#72-declarations), add to the list of local variable declaration spaces:

> […] Local declaration spaces are created by the following constructs:
>
> - **The guards in the same *member_initializer_list*, *element_initializer_list*, or *collection_expression* share a single nested local variable declaration space for variables declared directly in those guards.**

In [§7.6 Scopes](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/basic-concepts.md#76-scopes), add the corresponding scope:

> - The scope of a local variable declared in a *local_variable_declaration* […] is the *block* in which the declaration occurs.
> - **The scope of a variable declared directly in an initializer or element guard includes the guard, the guarded value or element, and every subsequent initializer or element in the same list, including any guards on those initializers or elements. It excludes the *initializer_target* of the member initializer whose guard declares the variable and ends with the enclosing initializer or collection expression.**

In [§9.4.4 Precise rules for determining definite assignment](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/variables.md#944-precise-rules-for-determining-definite-assignment), a new subsection is added:

The definite-assignment state at the start of a guarded operation is the state after the guard's *boolean_expression* when true. For a variable in scope after the operation, including one declared in the guard, its state there is the join of the state after the operation is evaluated and the state after the condition when false. Only reachable paths contribute to the join. The same control flow is used to determine the null-state of tracked expressions ([§8.9 Reference types and nullability](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/types.md#89-reference-types-and-nullability)).

### Expression tree conversions

In [§10.7.3 Evaluation of lambda expression conversions to expression tree types](https://github.com/dotnet/csharpstandard/blob/draft-v15/standard/conversions.md#1073-evaluation-of-lambda-expression-conversions-to-expression-tree-types):

> Not every lambda expression can be converted to expression tree types. **It is a compile-time error to convert a lambda expression containing a guarded initializer or element to an expression tree type.** […]

## Drawbacks

A `when` guard applies to one operation, so two sibling assignments that depend on the same condition each need a guard. The first guard can declare a local for the result and the second can reuse it without evaluating the condition again.

Existing code that starts with the tokens `when` and `(` can change meaning or stop compiling in locations where a guard can begin (see the [Ambiguities](#ambiguities) section).

## Alternatives

### Braces around guarded operations

We could let `when` guard a comma-separated group of member initializers. The braces could be optional for a single assignment or required after every guard in an object initializer:

```cs
var settings = new ConnectionSettings
{
    when (Uri.TryCreate(address, UriKind.Absolute, out var uri))
    {
        Host = uri.Host,
        Port = uri.Port,
    },
};
```

Both assignments depend on parsing the address, so grouping them tests the condition once without repeating it or saving its result in a local.

In a collection initializer, braces already enclose the arguments to one `Add` call. For a collection `C` with both `Add(int)` and `Add(int, int)`, the distinction only becomes apparent with a second argument:

```cs
new C { 1 };          // Add(1)
new C { { 1 } };      // Add(1)
new C { 1, 2 };       // Add(1), then Add(2)
new C { { 1, 2 } };   // Add(1, 2)
```

Under this proposal, `new C { when (x) { 1, 2 } }` guards one call to `Add(1, 2)`. If the braces instead group collection elements, the same text guards `Add(1)` followed by `Add(2)`. Requiring an outer pair of grouping braces would make a guarded two-argument call `when (x) { { 1, 2 } }`.

If `when (x)` was allowed to have optional braces, those braces would become required when surrounding what would have been a `{ 1, 2 }` single Add today. For example:

```cs
new Dictionary<int, string>
{
    { 1, "1" },
    when (test) { { 2, "2" } },
}
```

If braces were allowed or required for collection expression guards, it would introduce braces for the first time to a syntax which currently does not use them: `[80, when (test) { 8080, 8443 }]`.

Elsewhere in C#, `when` doesn't introduce a group. Removing a filter from a `catch` clause leaves the catch block in place, just as removing a guard from a switch label leaves its statements in place. For `when` to work that way here, the grouping braces would need a meaning without the guard. But there's no independent use for grouping sibling member assignments with braces, and there is the collision in meaning when adding braces (`.Add(1), .Add(2)` versus `.Add(1, 2)`).

### `if` pseudo-statements

An `if` block could test a condition once for several member initializers. Here `A` and `B` would be set together, while `C` would always be set:

```cs
new Obj { if (cond) { A = 1; B = 2; }, C = 3 }
```

This mixes two conventions. Inside the block, `A = 1;` looks like a statement, but `A` still names a member of the object being initialized. Outside the block, the comma introduces the next initializer. Allowing only assignments inside the block would be an arbitrary stopping point. An `else` would be useful, as would a local declaration to compute a value shared by `A` and `B`. Admitting ordinary statements would mean deciding how locals and initializer targets bind in the same block and what happens when control leaves before initialization is complete. We prefer a guard on one initializer operation to introducing a second way to write statement blocks.

### Void branches

With [void branches](https://github.com/dotnet/csharplang/discussions/10402), the deserializer could write `new ConnectionSettings { Port = port ?? void }`. A `void` branch of `?:`, `??`, or a switch expression would skip the enclosing assignment, so the final initializer would still see the right port. This also works for assignments outside initializers.

The main difficulty is that “do nothing” doesn't suggest assignment in particular. In `Connect(host, port ?? void)`, a reader might expect a missing port to omit the argument and call `Connect(host)`, or to skip the call altogether. The void-branches proposal rules out this use, but it's not clear which behavior we'd want if we extended it to invocations.

Even within an assignment, `void` reads like “go to next” without saying where evaluation resumes. In the command table, `[plugin.Name] = plugin is not null ? plugin.Run : void` would read `plugin.Name` before testing for null. The `void` branch would skip the store too late to prevent the exception. With `when (plugin is not null) [plugin.Name] = plugin.Run`, the whole operation that can be skipped follows the guard. The same boundary works for a nested initializer, an `Add` call, an element, or a spread.

### Factory methods returning a local

The [factory methods proposal](factory-methods.md) allows a caller to put an object initializer after a factory call. A factory can return an object creation expression directly, but it can't store a new class instance in an ordinary local, configure it, and return the local. We could allow a factory method or factory local function to return a specially designated local whose initialization continues through the `return` and into the caller:

```cs
static ConnectionSettings Read(int? port, string host)
{
    [Factory]
    ConnectionSettings Create()
    {
        init ConnectionSettings settings = new();
        if (port is int p)
            settings.Port = p;
        return settings;
    }

    return Create() { Host = host };
}
```

The `init` local syntax is illustrative. The designation could instead be implicit. Ordinary C# statements could be interleaved with `init` accessor calls in the factory. Neither `new` nor `return` in `Create` would run the final initializer. The caller could set `Host` through its `init` accessor and would run the final initializer once, after its own initializer finishes.

This would solve the deserializer problem even when several statements are needed to read one member. The cost is that the end of the object initializer in the factory is no longer the end of initialization. We may not want to give up that visible boundary, or to require a factory local function just to make one assignment conditional.
