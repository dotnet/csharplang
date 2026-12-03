# Discriminated union walkthrough

## What does it look like? Declare and consume

```csharp
public union Option<T>
{
    case None = default;
    case Some(T Value);

    // Normal method. Nothing DU specific here.
    public T GetValueOrDefault(T fallback) => this switch
    {
        .Some(var value) => value,
        .None => fallback
    };
}

Option<int> result = Parse("42");

string message = result switch
{
    .Some(var value) => $"Parsed {value}",
    .None => "Not an integer"
};

int valueOrZero = result.GetValueOrDefault(0);

// later...

static Option<T> Parse<T>(string text) where T : IParsable<T>
    => T.TryParse(text, provider: null, out var value)
        ? .Some(value)
        : .None;
```

- Declare a family of alternatives, construct values, and match their contents.

- Keep the declaration and consumption brief.

- Give users one first-class pattern across libraries and applications.

























## Why DUs?

- Model states and alternatives directly, with the data each one needs.

- Each value represents exactly one declared case, without type-union overlap such as `string`/`object`.

- Avoid invalid combinations of flags and nullable fields.

- To me, a good balance of brief state declarations, simple matching, and clear handling of every state.

- Pattern matching makes behavior explicit; exhaustiveness helps catch missing cases.

- An established functional pattern, increasingly common in mainstream languages.

- My experience: DUs are excellent for modeling systems.
  - LLMs seem to write especially clear, cohesive code for state machines and transitions built around DUs.
  - Possible virtuous circle: familiar training examples produce good generated code, encouraging more use.

























## How do we get there? Build on type unions

```csharp
union Result
{
    case Success(string Value);
    case Failure(int Code);
}

// translates to exactly:
union Result(Result.Success, Result.Failure)
{
    public sealed record Success(string Value);
    public sealed record Failure(int Code);
}
```

- Type unions provide the foundation for the broader [DU proposal][du].
  - One model to learn, teach, extend, and support in tooling.
  - Improvements to unions can benefit both forms.

- `case` declares the record and includes it in the union. More on this in the next section.

- Reuse conversions, matching, members, interfaces, and runtime inspection.

- Keep the syntax regular.
  - Short header, closed by default.
    - Future: open unions could apply to both type unions and case unions.
  - Cases share a declaration body with ordinary members.
    - Question: allow cases intermixed with members, or require cases to be grouped?

- Pro: `union` matches the terminology: discriminated union. :D

- An [enum-based alternative][enums] was also explored.
  - This walkthrough follows unions for consistency and reuse.

























## What is a case? A record

```csharp
union Result
{
    case Success(string Value);
    case Failure(int Code);
}

// Success is a nested declaration inside Result.
// Equivalent to:
public sealed record Success(string Value);

// All normal record behavior just falls out:
Result.Success success = Result.Success("Complete");
Result result = success;

string message = result switch
{
    Result.Success(var value) => value,
    Result.Failure(var code) => $"Failed with code '{code}'"
};

Result.Success updated = success with { Value = "Updated" };
```

- `case` is just shorthand for a public nested record (with a primary constructor).

- Properties and deconstruction follow record rules.

- The record model gives each case familiar data/value behavior.
  - Compare by contents, use as keys, and create updated values with `with`.
  - Keep each case's data and behavior together with little boilerplate.
  - Later: should the enclosing union have the same data/value behavior?

- Future: bodies and interfaces can extend the same model.
  - Nominal records with declared properties, as well as positional records.












### What does `object` see? The union wrapper. No change from type unions.

```csharp
Option<int> option = .Some(42);
bool typedMatch = option is Option<int>.Some; // true

object boxed = option;
bool objectMatch = boxed is Option<int>.Some; // false
```

- The enclosing union remains a struct wrapper.

- Case records convert into it; they do not inherit from it.

- Object-based libraries see the wrapper.
  - `OfType<Case>` does not automatically extract cases.
  - Runtime inspection can use the existing `IUnion` contract.

- This is a tradeoff of building on the union model.

























## Why give cases types? Their absence is painful

```csharp
union Payment
{
    case CreditCard(decimal Amount, string CardToken);
    case BankTransfer(decimal Amount, string Reference);
    case Cash(decimal Amount, decimal Tendered);
}

Payment payment = .CreditCard(42m, "saved-card");

string receipt = payment switch
{
    Payment.CreditCard cc => HandleCreditCard(cc),
    Payment.BankTransfer transfer => HandleBankTransfer(transfer),
    Payment.Cash cash => HandleCash(cash)
};

string HandleCreditCard(Payment.CreditCard cc) { ... }
string HandleBankTransfer(Payment.BankTransfer transfer) { ... }
string HandleCash(Payment.Cash cash) { ... }
```












### Where do we place the types?

- Currently, the design places `case` records as nested types inside the union.

- Question: nested types or sibling types in the containing scope?
  - Nesting affects generic identity: `Option<int>.None` and `Option<string>.None` are different types.
  - Could a shared `None` work across type arguments or different unions?
  - Keeping case types distinct can help prevent accidental mixing.

- Cases scoped under the containing union or enum: Swift, Rust, Scala, Zig.

























## How do we construct and match? Use case names

```csharp
Option<int>.Some some = Option<int>.Some(42);
Option<int>.None none = Option<int>.None;

Option<int> option = .Some(42);

int value = option switch
{
    .Some(var item) => item,
    .None => 0
};
```

- Construct with `.Some(value)`; match with `.Some(var value)`.
  - Builds on target-typed static member access.

- Swift uses leading-dot case syntax extensively. Positive reception from their ecosystem.

- `.Some(value)` names a type and invokes its constructor without `new`.
  - Invocable types could apply to:
    - Cases only.
    - Opt-in for other types.
    - All types.

- `.None` names a type but produces a particular instance.
  - Type-as-value binding could apply to:
    - Cases only.
    - Opt-in for other types.

- Questions:
  - Make `new` unnecessary, or prohibit it for case types?
  - Which shortened forms are essential for v1?

- The samples assume [Mads' target-typed generic inference][inference] and [Joseph's target-typed static member access][static-access].
  - `Option.Some(42)` with no type arguments on `Option` needs additional design.

























## How do we handle `default`? Give it meaning

```csharp
void DoSomething(Option<int> option = default) { ... }

Option<int> option = default;
Option<int>[] options = new Option<int>[10];

bool isNone = option is Option<int>.None; // true
bool firstIsNone = options[0] is Option<int>.None; // true



// The default case need not be an empty record:
union Measurement
{
    case Missing;
    case Reading(int Value, string? Unit) = default;
}

Measurement measurement = default;
bool isReading = measurement is Measurement.Reading(0, null); // true



// The same concept for type unions. Possible syntax:
union IntOrString(int = default, string);

IntOrString scalar = default;
bool isZero = scalar is 0; // true
```

- Zero initialization already produces union values. Users want those values to have meaning.

- `= default` gives them a designated case.

- Case data can be default-initialized: `default(Measurement)` represents `Reading(0, null)`.

- Designating a default is optional.
  - Without one, retain the existing no-case state.
  - Default case data receives nullable analysis.

- Null case data still belongs to its case: `Some(null)` is distinct from no case.

- The designated default is part of the type's contract. Changing it changes consumer behavior.

























## How do values compare? Same case, equal contents

```csharp
Option<int> first = .Some(42);
Option<int> same = .Some(42);
Option<int> different = .Some(0);

bool equal = first == same;        // true
bool unequal = first != different; // true

var values = new HashSet<Option<int>> { first, same };
int count = values.Count; // 1
```

- Equality requires the same case and equal contents under that record's rules.

- Lift records' equality and hashing members to the union, including `IEquatable<Option<T>>`.

- Follow records: `==` delegates to `Equals`.

Opinion:

- Every declared case is a record data value. The enclosing union should preserve that behavior.
  - Comparing union values should not require unwrapping cases or writing equality boilerplate.

- Most languages have value-like unions, or make it trivial for them to be value-like.

























## Future: who chooses storage? Authors and generators

- Default object-backed storage is sufficient for v1.

- Under existing rules, `union` declarations fix the storage implementation.

- Proposed hook: supplying `Value` makes the compiler defer storage and related implementation members to the author.
  - Any user can provide the implementation.

```csharp
public readonly partial union Expr
{
    case struct Number(int Value);
    case struct Name(string Identifier);
    case Add(Expr Left, Expr Right);

    private readonly byte _case;
    private readonly int _number;
    private readonly object? _reference;

    public object? Value => _case switch
    {
        0 => null,
        1 => Expr.Number(_number),
        2 => Expr.Name((string)_reference!),
        3 => (Add?)_reference
    };

    // The author also supplies constructors, typed access, and equality.
}
```

- Preserve the declared cases and required union API.

- The existing custom-union pattern already supports varied representations.
  - This hook extends that flexibility to `union` declarations.

- Source generators automate the same extension point.
  - Our [exploration][layouts] shows how generators can cover the union working group's varied layout strategies.


### How can fields be shared? A compact layout

```csharp
[UnionLayout(Layout = .Compact)]
public readonly partial union Expr
{
    case struct Number(int Value);
    case struct Name(string Identifier);
    case Add(Expr Left, Expr Right);
}

// The generator contributes storage like this:

public readonly partial union Expr
{
    private readonly byte _case;
    private readonly int _number;
    private readonly object? _reference; // Name.Identifier or the Add reference

    // Value, constructors, typed access, and equality use these fields.
}
```

- Users choose tradeoffs around allocations, size, copying, and runtime requirements.

- The illustrated compact strategy shares storage and avoids boxing struct cases on typed paths.
  - Packing and extraction rearrange case data.

- Keep construction, matching, and equality on typed access paths.
  - Reading object-valued `Value` boxes struct cases.

- Language defines the semantics and implementation contract.
  - Generators choose storage policy.
  - The same mechanism can serve ordinary type unions.

- Attribute syntax and strategy names are illustrative.
  - No commitment to ship every explored layout.


### How can access stay simple? Separate case fields

```csharp
[UnionLayout(Layout = .SeparateFields)]
public readonly partial union Expr
{
    case struct Number(int Value);
    case struct Name(string Identifier);
    case Add(Expr Left, Expr Right);
}

// The generator could instead use:

private readonly byte _case;
private readonly Number _number;
private readonly Name _name;
private readonly Add? _add;
```

- Copy complete case values directly, without rearranging case data.

- Simpler construction and extraction.

- Every value reserves space for every case.
  - More cases or more case data increase size and copying costs.

- Different workloads can choose different strategies.

- Future: runtime capabilities can enable new strategies without fixing the language to one layout.

























## Future: can a union gain cases? An open case set

```csharp
// Possible syntax:
public open union OperationState
{
    case Pending = default;
    case Completed(int Value);
}

string Describe(OperationState state) => state switch
{
    .Pending => "Pending",
    .Completed(var value) => $"Completed: {value}",
    _ => "A state added by a newer version"
};

// The same capability for type unions:
public open union Content(string, byte[]);
```

- An open case set lets later library versions add alternatives.

- Consumers provide a fallback for cases they do not know.

- The capability applies to both type unions and case unions.

- The open/closed contract travels across assembly references.

























## Future: can cases have bodies? Customize the record

```csharp
union Component
{
    case Text(string Content);
    case Button(string Label, Action OnClick) : IClickable
    {
        public void Click() => OnClick();
    }

    case Container
    {
        public required IReadOnlyList<Component> Children { get; init; }
        public int Spacing { get; init; } = 8;
    }
}
```

- Mix positional and nominal record cases.

- Supply members in a record body.

- Additional interfaces and record customization can follow.

























## Future: class or struct cases? Choose the record kind

```csharp
public readonly partial union Expr
{
    case struct Number(int Value);
    case struct Name(string Identifier);
    case Add(Expr Left, Expr Right);
}
```

- `case` declares a sealed `record`.

- `case struct` declares a `record struct`.

- Small struct cases can coexist with larger or recursive class cases.
  - Class cases retain references rather than inlining their fields.

- Record kind and storage selection are independent.
  - Default union storage boxes struct cases.

- Other declaration strategies remain possible.
  - Uniform `union struct` for all-struct cases.
  - Complete cases through matching partial declarations.

























## Future: can cases live in other files? Match partial declarations

```csharp
// Expr.cs
public partial union Expr
{
    case Number;
    case Add;
}

// Expr.Cases.cs
public partial union Expr
{
    public readonly partial record struct Number(int Value);
    public sealed partial record Add(Expr Left, Expr Right);
}
```

- Match a partial type declaration, including in another file.

- That declaration supplies the kind and body.

- Question: which type kinds can complete a case?

























## What should ship first? The core DU experience

- Core experience:
  - Concise declarations, typed cases, and pleasant construction and matching.
  - Meaningful defaults and value equality.

- Required design work:
  - Constructor invocation and type-as-value binding.
  - Preserve case construction and matching when the union comes from a referenced assembly.
  - Composition with target typing and inference.

- Focused decisions:
  - Nested or non-nested cases, and name lookup.
  - Readonlyness.
  - Direct construction of the enclosing union.

























[du]: https://github.com/dotnet/csharplang/blob/main/proposals/discriminated-unions/discriminated-unions.md
[inference]: https://github.com/dotnet/csharplang/blob/madstorgersen-target-typing-proposal/proposals/target-typed-generic-type-inference.md
[static-access]: https://github.com/dotnet/csharplang/blob/main/proposals/target-typed-static-member-access.md
[enums]: https://github.com/dotnet/csharplang/blob/main/proposals/discriminated-unions/data-carrying-enums.md
[layouts]: https://github.com/dotnet/csharplang/blob/main/proposals/discriminated-unions/union-case-types-and-layout.md
