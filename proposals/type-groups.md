# Type groups

Champion issue: [dotnet/csharplang#10458](https://github.com/dotnet/csharplang/issues/10458)

## Summary
[summary]: #summary

A *type group* represents the accessible types with a given name across all generic arities.

Given

```csharp
namespace Widgets
{
    class Queue { }
    class Queue<T> { }
    class Queue<T1, T2> { }
}
```

A lookup of the type group name `Queue` in `Widgets` would produce the set of unbound types `Queue`, `Queue<T>` and `Queue<T1, T2>`.

## Motivation
[motivation]: #motivation

Proposals like [Inference for constructor calls](inference-for-constructor-calls.md) and [Inference for type patterns](inference-for-type-patterns.md) apply generic type inference to generic *types* rather than generic *methods*.

This means we need to be able to lookup type names regardless of their generic "arity" - their number of type parameters. In the current specification there is no mechanism for that - any type name lookup is performed for a specific arity.

For methods, this is handled by "method groups", which are sets of methods with the same name, but different signatures, found by member lookup for e.g. simple names and member access expressions. This proposal introduces an equivalent notion of "type groups" and a corresponding lookup mechanism.

The above-mentioned proposals can then build on that to get a set of candidate types, to which they can apply their construct-specific type-inference and selection logic.

## Detailed design
[design]: #detailed-design

The proposal adds type-group-name lookup to [§7.8 Namespace and type names](https://github.com/dotnet/csharpstandard/blob/alpha-v12/standard/basic-concepts.md#78-namespace-and-type-names), and type groups to [§8.4 Constructed types](https://github.com/dotnet/csharpstandard/blob/alpha-v12/standard/types.md#84-constructed-types).

A full draft of the corresponding spec changes is in [MadsTorgersen/csharpstandard#2](https://github.com/MadsTorgersen/csharpstandard/pull/2). The changes are summarized below.

### Type group names

```diff
+ type_group_name
+     : identifier
+     | namespace_or_type_name '.' identifier
+     | identifier '::' identifier
+     ;
```

A *type_group_name* is resolved like a *namespace_or_type_name*, except that a single lookup, detailed below, considers all generic arities and produces a set of accessible unbound types. The set contains at most one type of each arity.

For the example above, `Widgets.Queue` produces the three declarations `Widgets.Queue`, `Widgets.Queue<T>`, and `Widgets.Queue<T1, T2>`. Once a set of type declarations has been found at a given level of nesting, lookup terminates. Thus, "inner" type declarations of any arity will shadow even "outer" declarations with other arities.

### Type groups

```diff
+ type_group
+     : type
+     | type_group_name
+     ;
```

A *type* produces a singleton type group. A *type_group_name* produces the set found by type-group-name lookup. This permits explicit types such as `Widgets.Queue<int>`, `int`, and `(int X, int Y)` wherever a consumer accepts a type group.

When both alternatives recognize the same text, *type_group_name* is preferred. Thus `Widgets.Queue` denotes the whole family in a type-group context even when the non-generic `Widgets.Queue` exists.

A consumer that needs type arguments applies the behavior-neutral inference machinery from [generalized generic type inference](generalized-type-inference.md) after type-group lookup.

### Lookup

Type-group-name lookup is one lookup across arities, not independent ordinary lookups combined afterward.

For an unqualified identifier, it follows the same lexical and import order as for *type_name*s: type parameters, nested types from the innermost containing type outward, and namespace scopes from the innermost namespace to the global namespace. At each namespace scope, directly declared entities and aliases precede imported types.

Lookup stops at the first non-empty result. To minimize differences with *type_name* lookup, namespaces with the same name cause an error rather than being ignored.

For `N.I` where identifiers are accessed off of a *namespace_or_type_name*, `N` is resolved first. A namespace contributes its directly contained entities named `I`; a class, struct, or interface contributes accessible nested types named `I` from itself and its bases. For `A::I`, the alias `A` must identify a namespace. As above, the result is valid only when every resulting entity is an accessible unbound type.

This mirrors how method groups work, and prevents "spooky action at a distance" where an added or changed declaration further out can invalidate results found closer to the point of usage. However, it can also be a source of breaking changes for constructs adopting this feature.

### Ambiguity and nested hiding

Different arities coexist, but two distinct results of the same arity are ambiguous:

```csharp
using North;
using South;

namespace North { class Queue<T> { } }
namespace South { class Queue<T> { } }

// Queue is ambiguous: both imported results have arity one.
```

The ambiguity is diagnosed during lookup rather than left for a consumer to resolve through inference or applicability.

A nested type declaration hides a base declaration only at the same arity:

```csharp
class Base
{
    public class Queue { }
    public class Queue<T> { }
}

class Derived : Base
{
    public class Queue<T> { }

    void M()
    {
        // Queue contains Base.Queue and Derived.Queue<T>.
    }
}
```

For each arity, the declaration in the most derived type wins. If no same-arity declaration is more derived than all the others, lookup is ambiguous.

### Relationship to method groups

The analogy is limited to the separation of lookup from later binding. A method group may contain several methods with the same parameter count; a type group contains at most one declaration per arity. Same-arity ambiguity is a lookup error, not a candidate-selection question.

## Compatibility

Type groups alone change no programs because this proposal does not add them to an existing grammar context.

However, when a consuming feature changes to use type-group-based instead of arity-specific lookup, behavior may change in some cases. In particular, a nearer declaration of any arity can stop cross-arity lookup where an existing arity-specific lookup would continue. Each consuming feature must account for that impact.

## Alternatives
[alternatives]: #alternatives

- **Lookup once per arity:** Combining independent ordinary lookups would allow a lookup for one arity to pass a nearer declaration of another arity, contrary to the single name lookup defined here. As a downside, there are infinitely many possible arities to try, so the implementation would have to be smart about that.
- **Prefer a non-generic type:** Recognizing a type group only when ordinary lookup fails would prevent `Queue<T>` from participating whenever `Queue` also exists. This would be less breaking but also less analogous with method group lookup.
- **Defer same-arity ambiguity:** Letting consumers distinguish same-arity declarations through applicability would make name lookup consumer-dependent. Since such consumer logic is likely to use type inference based on e.g. inheritance relationships with types in the context, it is likely that this could work. However, it would increase differences with arity-specific lookup. Most importantly, it would mean that some situations could be resolvable with type inference even as explicitly passing type arguments would be ambiguous. Of course this raises the possibility of disambiguating even bound types via context. At the end of the day, people shouldn't have ambiguous generic types in the first place, so throwing effort at that scenario seems low-value.

## Open questions
[open]: #open-questions

### Is "type group" user-facing terminology?

The specification needs a term for the set passed from lookup to a consumer. It remains to decide whether diagnostics and user documentation should expose *type group* or reserve it for the language specification.
