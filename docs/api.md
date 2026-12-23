# Go API

The functions that a program uses, and how they behave. The signatures are also on [pkg.go.dev](https://pkg.go.dev/github.com/NSXBet/rule).

## Engine

| Call | What it does |
| --- | --- |
| `NewEngine()` | Creates a strict engine with exact decimals |
| `NewEngineWithOptions(opts...)` | The same, with `WithLenientMode()`, `WithFloatMath()` or both |
| `engine.Evaluate(text, context)` | Answers `true` or `false`. The first time it sees a text, it also parses it and keeps the result |
| `engine.AddQuery(text)` | Parses a rule and keeps it, without evaluating |
| `engine.CompileRule(text)` | The same, and returns the parsed rule |
| `engine.EvaluateCompiled(compiled, context)` | Evaluates a parsed rule, without looking for its text |
| `engine.ClearCache()` | Forgets every parsed rule |

[`WithLenientMode`](lenient-mode.md) changes what a missing field means. [`WithFloatMath`](language.md#exact-mode-and-float-mode) changes decimals to `float64`.

`context` is a `rule.D`, another name for `map[string]any`. The engine only reads it. It can be `nil`: every field is then missing. See [the Go types that a rule understands](language.md#values-that-come-from-go).

```go
compiled, err := engine.CompileRule(`price lt 100`)
if err != nil {
	return err
}

ok, err := engine.EvaluateCompiled(compiled, rule.D{"price": 50}) // true
```

A parsed rule does not belong to the engine that made it. Another engine can evaluate it, with its own options. Do not change its `AST`.

## Parsed rules in memory

Each engine keeps the rules that it parsed, by their exact text. Two texts that differ in one space are two rules.

**Nothing leaves this cache by itself.** It grows with each new text, until `ClearCache`. Do not write values inside the text:

```go
for _, id := range ids {
	// Keeps one more rule for each id
	engine.Evaluate(fmt.Sprintf(`user.id eq %d`, id), data)

	// Keeps one rule
	engine.Evaluate(`user.id eq wanted`, rule.D{"user": user, "wanted": id})
}
```

This also keeps a text with quotes from changing the rule.

A rule with an error is not kept, so it is parsed again each time. To drop one group of rules, give it its own engine.

| Call `AddQuery` first when | Let `Evaluate` parse when |
| --- | --- |
| The rules are known when the program starts | The rules appear while it runs |
| You want to find an invalid rule before you need it | An invalid rule can be an error of that request |

## Errors

With an error, the answer is `false`. If you ignore the error, a broken rule looks like one that did not match.

**The text of the rule** is the main source. `AddQuery` finds all of these. It does not know your fields, so it does not find a misspelled one, or a [character that is ignored](language.md#characters-that-are-ignored).

**The values** can cause an error only in two cases: a [decimal function](language.md#decimal-functions) that gets something that is not a number, and a `json.Number` that is not a decimal or is too large. Every other wrong type is a `false`.

Most errors are a `*rule.EngineError`, with a `Code`, and work with `errors.Is` and `errors.As`:

```go
_, err := engine.Evaluate(`round(total, 2) ge 10`, rule.D{"total": "ten"})

fmt.Println(errors.Is(err, rule.ErrInvalidMathOperand)) // true

var ruleErr *rule.EngineError
if errors.As(err, &ruleErr) {
	fmt.Println(ruleErr.Code) // INVALID_MATH_OPERAND
}
```

Do not use a type assertion: some errors are joined, and only `errors.As` finds them.

| Variable | Code | When |
| --- | --- | --- |
| `ErrEmptyQuery` | `EMPTY_QUERY` | The text is empty |
| `ErrUnterminatedString` | `UNTERMINATED_STRING` | A quote is not closed |
| `ErrMissingOperator` | `MISSING_OPERATOR` | Two values with no operator between them |
| `ErrTrailingTokens` | `TRAILING_TOKENS` | Something is left after the end of the rule |
| `ErrEmptyParentheses` | `EMPTY_PARENTHESES` | `()` |
| `ErrInvalidInOperand` | `INVALID_IN_OPERAND` | `in` with something that cannot be a list |
| `ErrInvalidStringOp` | `INVALID_STRING_OP` | `co`, `sw` or `ew` with a number or a boolean in the rule |
| `ErrInvalidPresenceOp` | `INVALID_PRESENCE_OP` | `pr` on something that is not a field |
| `ErrInvalidQuantifierTarget` | `INVALID_QUANTIFIER_TARGET` | `any`, `all` or `none` on something that is not a field |
| `ErrQuantifierRequiresParens` | `QUANTIFIER_REQUIRES_PARENS` | `any`, `all` or `none` without `(` |
| `ErrWhereRequiresParens` | `WHERE_REQUIRES_PARENS` | `where` without `(`, or not on a field |
| `ErrEmptyWherePredicate` | `EMPTY_WHERE_PREDICATE` | `where ()` |
| `ErrWhereRequiresLengthOrQuantifier` | `WHERE_REQUIRES_LENGTH_OR_QUANTIFIER` | Nothing valid after `where (...)` |
| `ErrWhereRequiresLength` | `WHERE_REQUIRES_LENGTH` | `where (...)` with a dot and another name |
| `ErrInvalidUnwrapField` | `INVALID_UNWRAP_FIELD` | `unwrap` without the name of a field |
| `ErrUnknownMathFunction` | `UNKNOWN_MATH_FUNCTION` | A function that does not exist |
| `ErrInvalidMathArguments` | `INVALID_MATH_ARGUMENTS` | Too many or too few arguments |
| `ErrInvalidMathPrecision` | `INVALID_MATH_PRECISION` | `places` is not an integer from 0 to 1000 |
| `ErrInvalidMathOperand` | `INVALID_MATH_OPERAND` | A function got something that is not a number, in the rule or in the context |
| `ErrInvalidDecimal` | `INVALID_DECIMAL` | A number that is not a decimal, or beyond the [limits](language.md#limits-of-exact-numbers) |
| `ErrFloatMathOverflow` | `FLOAT_MATH_OVERFLOW` | Only with `WithFloatMath`: the number does not fit |

Other syntax errors, such as `expected ), got EOF at position 4`, have a message and no code. The position counts words and symbols, not characters.

The package exports more variables. `ErrInvalidNode`, `ErrInvalidOperator` and `ErrInvalidLiteral` are for a tree that your code builds by hand. The others, such as `ErrRuleNotFound` and `ErrUnbalancedParens`, are never returned.

## Concurrency

One engine can serve many goroutines at the same time. Parsed rules are in a concurrent map, and each evaluation has its own state. The tests share one engine between 1,000 goroutines, and the CI runs them with the race detector.

- **Do not call `ClearCache` while another goroutine is in `Evaluate`.** `Evaluate` can panic with a nil pointer, when the rule disappears between its parsing and its use. `EvaluateCompiled` does not read the cache, so it is safe.
- **Do not write to a context while a rule reads it.** The engine does not copy the map.

## Rules that come from users

- Limit the length of the text. The parser has no limit of size or of depth.
- Limit how many different texts one engine sees, or clear it, because the cache only grows.
- Limit the lists of the context. The time of `any`, `all`, `none`, `where` and `unwrap` grows with the number of items.

A rule only reads the context. It cannot call your code, write, or loop without end.

## The parsed rule

`rule.ParseRule(text)` returns the tree of a rule, an `*ASTNode`, without an engine. Use it to list the fields of a rule or to write it in another format.

The nodes keep numbers as `float64`. `Value.NumberText()` gives the text that was in the rule, and is the one to use when you write the rule again:

```go
node, err := rule.ParseRule(`price eq 0.10`)
if err != nil {
	return err
}

fmt.Println(node.Right.Value.NumberText()) // 0.10
```

For a number that was created in Go, it formats `IntValue` when `IsInt` is true, and the shortest form of `NumValue` when it is not.
