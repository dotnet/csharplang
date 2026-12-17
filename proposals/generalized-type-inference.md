# Generalized generic type inference

Champion issue: https://github.com/dotnet/csharplang/issues/9626

## Summary
[summary]: #summary

This proposal does not add new behavior, but changes the specification of generic
type inference to be independent of the construct wherein it is used. This
prepares for other proposals adding type inference to other language constructs
beyond methods.

## Motivation
[motivation]: #motivation

Type inference is currently described mostly as a property of method invocation.
But the underlying job is more general: combine information from a generic
declaration with information from the context where it is used, and infer its type
arguments.

This generalization is built upon by the
[constructor inference](inference-for-constructor-calls.md) and
[type-pattern inference](inference-for-type-patterns.md) proposals to add type inference to other language constructs.

In addition, [target-derived generic type inference](target-derived-generic-type-inference.md) and [target-typed generic type inference](target-typed-generic-type-inference.md) build on these mechanics to support target types impacting the result of type inference.

Finally, the [generic type inference through union case types](union-case-type-inference.md)
proposal builds on the same mechanics to extend lower-bound and upper-bound
inference across union/case relationships.

## Detailed design
[design]: #detailed-design

A full draft of the corresponding spec changes is in
[MadsTorgersen/csharpstandard#1](https://github.com/MadsTorgersen/csharpstandard/pull/1) and updates [§12.6.3 Type inference](https://github.com/dotnet/csharpstandard/blob/alpha-v12/standard/expressions.md#1263-type-inference).
This proposal explains the design rather than duplicating that full specification change.

### Construct-neutral inference

Type inference takes inputs from both a generic construct and the context in which
it is used.

From the generic construct it gets:

- Type parameters and their constraints.
- Parameter types.

From the context it gets:

- Argument expressions corresponding to the parameter types.

If inference succeeds, it produces a type argument for each type parameter. A
construct-specific *adapter* says where each input comes from. The core algorithm
does not know whether it is serving a method, a constructor, or some future generic
construct.

Argument-derived inference continues as today. The existing first and second
phases are otherwise unchanged.

### Type inference for generic methods

Type inference for generic method invocations is no longer described in and of itself but rather in terms of how the generalized construct-neutral algorithm maps to method calls.

## Drawbacks
[drawbacks]: #drawbacks

The generalized presentation is also more abstract than the current
method-oriented specification.
