# Performance

What allocates memory, what does not, and how long it takes. All the numbers of this page are from an Apple M4 Pro with Go 1.25.0, in December 2026, with other programs running. Times are the median of three or five runs, as in the command of each section. The allocations are the same in every run, but a different Go version can change them.

## Allocations

Evaluating a rule that the engine already parsed does not allocate when the rule compares values that Go already has: numbers, texts, booleans, and dates as RFC 3339 text or as a number. Other values have a cost:

| What the rule reads | Allocations | Bytes |
| --- | --- | --- |
| Numbers, texts and booleans, at any depth | 0 | 0 |
| A missing field, `pr`, `.length`, `and`, `or`, `not` | 0 | 0 |
| `in` with a list written in the rule | 0 | 0 |
| A date as RFC 3339 text or as a number, also with `dl` and `dg` | 0 | 0 |
| A list from the context, with `in`, `any`, `all`, `none`, `where` or `unwrap` | 1 each time the list is read | 24 |
| A number from the context with `co`, `sw` or `ew` | 1 | The length of the text, such as 8 for `1.234567` |
| A `time.Time`, with any operator but `pr` | 3 | 128 |
| A date as a text of seconds, such as `"1720558320"` | 3 | 96 |
| A text that is not a date, with a date operator | 6 | 144 |
| A `json.Number`, compared with a number | About 20 | 424 to 616 |
| `round`, `trunc`, `floor`, `ceil` | 20 to 32 | 472 to 792 |
| The last two, with `WithFloatMath` | 0 | 0 |
| The first evaluation of a text, which parses it | 19 for `user.age gt 18` | 6,080 |

A list inside another is read once for each item of the outer one: with two orders, `orders all (items any (price gt 1))` reads three lists. A `time.Time` costs more than a text because the engine also formats it. When this matters, pass `t.Unix()`.

The benchmarks of the repository cover the common cases. This test measures any rule:

```go
func TestAllocations(t *testing.T) {
	engine := rule.NewEngine()
	data := rule.D{"user": rule.D{"age": 25}}

	n := testing.AllocsPerRun(100, func() {
		engine.Evaluate(`user.age gt 18`, data)
	})
	t.Logf("%v allocations", n)
}
```

## Time

```sh
go test . -run '^$' -bench '^BenchmarkOptimizedEngine' -benchmem -benchtime=200ms -count=3
```

The rules are parsed before the clock starts. The time includes finding the rule by its text. Median of three runs:

| Benchmark | What it evaluates | ns/op | Allocations |
| --- | --- | --- | --- |
| `Simple` | `x eq 10` | 24 | 0 |
| `NestedProps` | A text four levels deep | 43 | 0 |
| `StringOps` | Two text comparisons | 56 | 0 |
| `Complex` | Three comparisons with `and` and `or` | 61 | 0 |
| `ArrayLength` | `.length` | 24 | 0 |
| `InOperator` | `in` with a list from the context | 51 | 1 |
| `QuantifierAny`, `All`, `None` | One quantifier over a list | 82 to 90 | 1 |

`BenchmarkDateTimeOperators` has the dates: about 30 ns for a number of seconds and 70 ns for an RFC 3339 text, without allocation.

The first evaluation of a short rule such as `user.age gt 18` took about 2,000 ns, against 33 ns for the next ones. Call [`AddQuery`](api.md#parsed-rules-in-memory) at the start when this matters.

## Exact and float decimals

```sh
go test ./test -run '^$' -bench '^BenchmarkMathModes$' -benchmem -benchtime=300ms -count=5
```

Each line is a whole rule, such as `round(value, 2) eq 1.23`, with `1.234` as a `float64` or as a `json.Number`. The rules are parsed before, and `EvaluateCompiled` runs them.

| Function and value | Exact ns/op | Exact B/op | Exact allocs/op | Float ns/op |
| --- | --- | --- | --- | --- |
| `round`, `float64` | 668 | 744 | 31 | 24 |
| `round`, `json.Number` | 653 | 792 | 32 | 38 |
| `floor`, `float64` | 563 | 640 | 28 | 23 |
| `floor`, `json.Number` | 568 | 688 | 29 | 39 |
| `ceil`, `float64` | 571 | 688 | 29 | 23 |
| `ceil`, `json.Number` | 588 | 736 | 30 | 38 |

The float mode does not allocate in any line. It [can round to another decimal](language.md#exact-mode-and-float-mode).

## Counts with unwrap

```sh
go test . -run '^$' -bench '^BenchmarkUnwrapCount$' -benchmem -benchtime=300ms -count=5
```

`unwrap` goes through the list and its children. The `where` column counts the same items in a list that is already flat, and does not include the time to make it. The rule is `odd ge 0.5`, and half of the items match.

| List | Items tested | `unwrap` ns/op | `where` ns/op |
| --- | --- | --- | --- |
| 8 items, no wrapper | 8 | 266 | 216 |
| 4 items and 4 wrappers with 4 children | 20 | 539 | 446 |
| 8 wrappers with 4 children | 32 | 772 | 682 |
| 64 wrappers with 4 children | 256 | 5,798 | 4,930 |
| 8 wrappers with 32 children | 256 | 4,990 | 4,890 |

Every line has 1 allocation of 24 bytes.

## Next to nikunjy/rules and text/template

```sh
go test . -run '^$' -bench '^BenchmarkComparison' -benchmem -benchtime=300ms -count=5
```

**Read this table with care: the three columns do not do the same work.** This engine has the rule parsed before the clock starts. The benchmark calls `rules.Evaluate` of [`nikunjy/rules`](https://github.com/nikunjy/rules) v1.5.0, which parses the rule each time. So most of that column is parsing. That library can also keep a parsed rule, with `parser.NewEvaluator`, and the repository does not measure it. `text/template` has its template parsed before, and writes a text.

| Rule | This engine | `rules.Evaluate`, with parsing | `text/template` |
| --- | --- | --- | --- |
| `x eq 10` | 24 ns, 0 allocs | 2,664 ns, 88 allocs | 458 ns, 14 allocs |
| `(user.age gt 18 and status eq "active") or user.name co "Admin"` | 61 ns, 0 allocs | 8,259 ns, 190 allocs | 1,024 ns, 28 allocs |
| `name co "John" and email ew ".com"` | 57 ns, 0 allocs | 4,686 ns, 128 allocs | 695 ns, 17 allocs |
| `color in ["red", "green", "blue"]` | 29 ns, 0 allocs | 3,913 ns, 106 allocs | 497 ns, 16 allocs |
| `user.profile.settings.theme eq "dark"` | 43 ns, 0 allocs | 3,940 ns, 108 allocs | 581 ns, 21 allocs |
| Five short rules, one after the other | 148 ns, 0 allocs | 19,980 ns, 458 allocs | 2,217 ns, 62 allocs |
| `created_at af updated_at and timestamp be 1720558400` | 94 ns, 0 allocs | No date operators | Not measured |

`make bench` runs every benchmark of the repository.
