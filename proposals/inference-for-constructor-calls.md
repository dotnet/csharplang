# Type inference for constructor calls

Champion issue: [dotnet/csharplang#9627](https://github.com/dotnet/csharplang/issues/9627)

## Summary
[summary]: #summary

An object creation can omit the type arguments of a generic type when they can be inferred from the constructor arguments and target type.

## Motivation
[motivation]: #motivation

Generic types often have factory methods only because method calls can infer type arguments and constructor calls cannot:

```csharp
var pair = Pair.Create("answer", 42);
var pair = new Pair("answer", 42); // Pair<string, int>
```

This is also needed when a generic case type is constructed through its generic base type:

```csharp
Option<string> option = new Some("Hello"); // Some<string>
```

Inferring from the `Option<string>` target through the union/case relationship relies on [generic type inference through union case types](union-case-type-inference.md).

Today `Some<string>` must be written explicitly or hidden behind a factory method even though the argument and target contain the required type information.

## Detailed design
[design]: #detailed-design

A full draft of the specification changes is at [MadsTorgersen/csharpstandard#3](https://github.com/MadsTorgersen/csharpstandard/pull/3). They update [§12.6.3 Type inference](https://github.com/dotnet/csharpstandard/blob/alpha-v12/standard/expressions.md#1263-type-inference) and [§12.8.17.2 Object creation expressions](https://github.com/dotnet/csharpstandard/blob/alpha-v12/standard/expressions.md#128172-object-creation-expressions). The changes are summarized below.

The proposal builds on [generalized type inference](generalized-type-inference.md) which enables type inference for language constructs other than methods, the [type groups](type-groups.md) proposal which provides lookup for type names regardless of generic arity, and the [target-typed generic type inference](target-typed-generic-type-inference.md) proposal which adds target-typed inference to methods but also specifies many of the underlying target-typing mechanics relied on in this proposal.

### Syntax and lookup

Object creation accepts a `type_group` as defined by the type groups proposal. Lookup can therefore produce accessible same-name types of different arities. An explicitly bound type, including the implied type of `new()`, produces a singleton group and works as usual.

Lookup completes before constructors are considered. Constructor binding operates on the resulting group.

### Constructor inference and candidates

For each accessible constructor of each unbound generic type in the group, inference uses:

- the containing type's type parameters;
- the constructor parameter types and corresponding object-creation arguments;
- the containing type with its type parameters as the result type; and
- the target type supplied during target-aware binding, if any.

This supports inference from the target alone or together with arguments:

```csharp
public class MyCollection<T> : IEnumerable<T>
{
    public MyCollection() { ... }
}

// 'T' = 'string' inferred from target type
IEnumerable<string> c = new MyCollection();

IEnumerable<string> list = new C(5);     // C<string, int>
```

In the second example, the argument infers `C`'s count type and the target infers its element type. The linked inference proposals define how these inputs produce bounds and type arguments.

Inference is performed separately for each constructor. Failure to match arguments to parameters or infer all containing-type arguments removes that constructor from consideration.

After substitution, the constructed containing type and constructed types in the parameter list must satisfy their constraints, and the substituted parameter list must be applicable to the arguments. Constructors of bound types require no inference and are candidates when accessible and applicable. A struct's implicit default constructor participates on the same basis.

### Selection and result

Candidates from every bound and unbound type in the group form one set. A bound non-generic type is not tried before unbound generic types. Type-group lookup deliberately preserves types of different arities for one later binding operation, just as method-group lookup preserves methods for overload resolution.

Normal overload resolution selects the best constructor using substituted parameter types. For better-function-member rules, a constructor of a generic or non-generic type is treated like a generic or non-generic method, respectively: the containing type's parameters and inferred arguments stand in for method type parameters and arguments.

No applicable candidate or no unique best candidate causes regular binding to fail as described below. The result type is the type containing the selected constructor, with inferred arguments substituted. Selecting a struct's implicit default constructor produces the default value of that constructed struct type.

Object and collection initializer contents are processed after constructor selection and do not contribute inference bounds. Dynamically bound object creation continues to require a singleton group containing a bound class or struct type.

### Target-aware binding

Object creation expressions are added to the set of expression forms that support ***target-aware binding***, as defined by the [target-typed generic type inference](target-typed-generic-type-inference.md) proposal. Target-aware binding means that if regular candidate selection fails, later conversion to a type `T` can try binding again with `T` as a target type, flowing that type to type inference and allowing other candidates to become applicable.

Object creation uses that mechanism when regular candidate selection leaves no candidate or no unique best constructor: the expression is deemed ***target-dependent***, and target-aware binding supplies the target type to constructor inference.

## Compatibility

- An accessible same-name generic type can add candidates to an existing object creation, changing the selected constructor or making the expression ambiguous.
- Type-group lookup can find same-arity types that previous arity-specific lookup did not consider together, making lookup ambiguous before constructor selection.
- Target-derived bounds can change an argument-only inference result, allow a new candidate, or conflict with argument-derived bounds.
- Target-aware binding can make a previously invalid conversion succeed, affecting enclosing overload resolution.
- Adding a same-name generic type can make dynamic construction invalid because dynamic construction requires a singleton bound type group.

## Alternatives
[alternatives]: #alternatives

### Phased fallback

Constructor binding could try an existing bound type first and consider unbound generic types only if that produces no applicable constructor. This would preserve more existing selections, but it would discard candidates from a lookup result that deliberately groups types across arities. This proposal instead performs one selection over the complete group.

## Open questions
[open]: #open-questions

### Dynamic inference

Should dynamically bound object creation ever support inference for constructors of generic types? The current design does not.

### Initializer bounds

Should object or collection initializer contents ever contribute inference bounds? The current design selects a constructor first.
