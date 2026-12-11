# Target-derived generic type inference

Champion issue: https://github.com/dotnet/csharplang/issues/9626

## Summary
[summary]: #summary

Generic type inference may optionally take a generic construct's result type and
the consuming context's target type as inputs. When both are supplied, the target
may contribute bounds along with the arguments.

Arguments and targets constrain inference in opposite directions. A value argument
must fit into its parameter, so it generally contributes a lower bound. A by-value
result must fit into its target, so the target contributes an upper bound. A
by-reference result, just like a by-ref argument, aliases storage rather than merely producing a value, so its
target contributes an exact bound instead.

## Motivation
[motivation]: #motivation

The [target-typed generic type inference](target-typed-generic-type-inference.md),
[constructor inference](inference-for-constructor-calls.md), and
[type-pattern inference](inference-for-type-patterns.md) proposals all rely in construct-specific ways on target types as input to type inference. This proposal provides the shared mechanics for that within the type inference algorithm itself.

## Detailed design
[design]: #detailed-design

This proposal depends on the
[generalized generic type inference](https://github.com/dotnet/csharplang/blob/ed20eea13c0e655b907e8a8054553ecee62eb0aa/proposals/generalized-type-inference.md) reformulation of the generic type inference framework.

A full draft of the corresponding spec changes is in [MadsTorgersen/csharpstandard#9](https://github.com/MadsTorgersen/csharpstandard/pull/9) and updates [§12.6.3 Type inference](https://github.com/dotnet/csharpstandard/blob/alpha-v12/standard/expressions.md#1263-type-inference). This proposal explains the design rather than duplicating that full specification change.

In addition to today's existing argument-derived inputs,
type inference may receive:

- A result type and whether the result is by-value or has a specific ref kind.
- A target type and whether the target is by-value or has a specific ref kind.

Here *result* means the type produced by the generic construct. *Target* means the
type expected by the context consuming that result. Both may be
by-value or by-reference.

### Target-derived bounds

When both a result and a target are supplied, the first phase gathers bounds from
them:

- If both are by-value, perform an upper-bound inference from the target type to
  the result type.
- If both are by-reference, perform an exact inference from the target type to the
  result type.
- Otherwise, the result and target do not contribute bounds to each other.

The direction is worth calling out. The construct produces its result and the
context consumes it. Inference must therefore choose type arguments that make the
result fit the target. This is the reverse of the usual argument-to-parameter flow,
where the parameter must be able to receive the argument.

By-reference flow is deliberately exact, as `ref` result and its target designate the same storage.

Other proposals specify how targets and results are provided for inference with specific constructs; this proposal just spells out how those contribute to the bounds of the inference mechanism once provided.
