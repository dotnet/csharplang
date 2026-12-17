# Attributes on union case types

Champion issue: <https://github.com/dotnet/csharplang/issues/10415>

## Summary
[summary]: #summary

Allow attributes on individual case types in a union declaration, applying them to the corresponding synthesized constructor parameters.

## Motivation
[motivation]: #motivation

Annotating constructor parameters currently requires implementing a union type by hand rather than using a union declaration.
Supporting attributes on case types removes that need.

## Detailed design
[design]: #detailed-design

This proposal extends [Union declarations](csharp-15.0/unions.md#union-declarations).

### Syntax

Update the *case_types* production to allow attributes before each case type:

```diff
 case_types
-    : type (',' type)*
+    : case_type (',' case_type)*
+    ;
+case_type
+    : attributes? type
     ;
```

### Binding and Emit

Attributes on a `case_type` are applied to the parameter of its synthesized union constructor.
The default attribute target is `param`; an explicit `param:` target is also permitted.

Binding scope for the attributes matches the scope used to bind `case_type`s:
- Type parameters of the union type are in scope
- Members of union type are not in scope
- Constructor parameter synthesized by compiler for the `case_type` is not in scope. Even inside a `nameof`.

Attribute validation follows the same rules as for an explicitly declared constructor parameter with the
following restrictions:
- `Optional`, `DefaultParameterValue`, `DecimalConstant` and `DateTimeConstant` attributes are disallowed
to prevent ability to make the `case_type` parameter optional.
- `NotNull` attribute is disallowed as well because synthesized constructor doesn't enforce it.

