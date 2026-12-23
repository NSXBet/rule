<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-hero-dark.svg">
  <img src=".github/assets/banner-hero-light.svg" alt="rule: write a condition as text, get true or false for your data. Nested fields, lists, dates and exact decimals, in one Go package. For Go 1.24.3 or newer, with one dependency, and with race tests in the CI. MIT license." width="100%">
</picture>

<p align="center">
  <a href="#get-started"><b>Get started</b></a>&nbsp;·&nbsp;
  <a href="#operators"><b>Operators</b></a>&nbsp;·&nbsp;
  <a href="#what-may-surprise-you"><b>What may surprise you</b></a>&nbsp;·&nbsp;
  <a href="#in-a-service">In a service</a>&nbsp;·&nbsp;
  <a href="#memory-and-speed">Memory and speed</a>&nbsp;·&nbsp;
  <a href="#development">Development</a>&nbsp;·&nbsp;
  <a href="#license">License</a>
</p>

# rule

A Go package that evaluates a condition written as text against your data, and answers `true` or `false`. It is for programs that keep their conditions outside the code, in a file or a database.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-get-started-dark.svg">
  <img src=".github/assets/section-get-started-light.svg" alt="Get started: rule / install and evaluate" width="100%">
</picture>

## Get started

It needs Go 1.24.3 or newer, and brings one dependency, a concurrent map:

```sh
go get github.com/NSXBet/rule
```

```go
import "github.com/NSXBet/rule"

engine := rule.NewEngine()

data := rule.D{"user": rule.D{"age": 25, "plan": "pro"}}

ok, err := engine.Evaluate(`user.age ge 18 and user.plan in ["pro", "team"]`, data)
fmt.Println(ok, err) // true <nil>
```

`rule.D` is another name for `map[string]any`, so what `json.Unmarshal` writes in one also works. Create one engine and share it: it keeps each rule parsed after the first use.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-operators-dark.svg">
  <img src=".github/assets/section-operators-light.svg" alt="Operators: rule / the language at a glance" width="100%">
</picture>

## Operators

| For | Operators | Example |
| --- | --- | --- |
| Equality | `eq` `ne`, or `==` `!=` | `status ne "closed"` |
| Order | `lt` `le` `gt` `ge` | `score ge limits.minimum` |
| Text: contains, starts, ends | `co` `sw` `ew` | `email ew "@example.com"` |
| Membership | `in` `not in` | `role in ["admin", "editor"]` |
| Presence of a field | `pr` | `user.phone pr` |
| Logic, in the order they apply | `not` `and` `or` | `not (age lt 18) and vip eq true` |
| Dates: equal, before, after | `dq` `dn` `be` `bq` `af` `aq` | `starts_at af "2026-01-01T00:00:00Z"` |
| Age in days: less, more | `dl` `dg` | `last_login dl 30` |
| Lists of objects | `any` `all` `none` | `items any (price gt 100)` |
| Counts | `.length` `where` `unwrap` | `items where (price gt 100).length ge 2` |
| Decimals | `round` `trunc` `floor` `ceil` | `round(total, 2) ge 10.50` |

Operators are words, in lowercase: `<`, `>`, `&&` and `AND` do not exist. There is no arithmetic. The [language reference](docs/language.md) has every operator, with its limits.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-what-may-surprise-you-dark.svg">
  <img src=".github/assets/section-what-may-surprise-you-light.svg" alt="What may surprise you: rule / missing, nil, types, dates" width="100%">
</picture>

## What may surprise you

When a value is missing or has the wrong type, a comparison answers `false`, not an error. In most rules this is what you want. With `not`, the same `false` becomes `true`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/diagram-comparison-dark.svg">
  <img src=".github/assets/diagram-comparison-light.svg" alt="A comparison answers, it rarely fails. The engine decides one comparison in this order. First, a value that must be a number and is not, such as text or NaN in round, or a broken json.Number: this is an error, and the answer is false. Second, a missing field: the answer is false, or true in lenient mode. Third, two values of different types, such as 25 and the text 25, or a text that is not a date: the answer is false, but true for ne, dn and not in. Last, the two values are compared, and the answer is true or false. The operator not turns the answer around, so not (plan eq &quot;free&quot;) is true when plan is missing." width="100%">
</picture>

| Rule | Context | Result | Why |
| --- | --- | --- | --- |
| `plan ne "free"` | `{}` | false | With a missing field, even `ne` is false |
| `not (plan eq "free")` | `{}` | true | And `not` turns that around |
| `phone pr and phone eq ""` | `{"phone": null}` | true | `nil` is present, and reads as empty text |
| `age eq "25"` | `{"age": 25}` | false | A number is never equal to a text |
| `roles in ["admin"]` | `{"roles": ["admin"]}` | false | The list goes on the right: `"admin" in roles` |
| `name eq "ANA"` | `{"name": "Ana"}` | true | Text ignores the case of A to Z, except with `lt` `le` `gt` `ge` |
| `id eq "9007199254740993"` | `{"id": "9007199254740993"}` | false | In a rule, a quoted integer above 2^53 becomes a number |
| `total eq 0.3` | `{"total": 0.30000000000000004}` | false | `float64` is binary. `round(total, 2) eq 0.3` is true |
| `day af "2026-01-01"` | `{"day": "2026-06-01T00:00:00Z"}` | false | A date needs a time and a zone (RFC 3339), or is a number of seconds |
| `expires_at dl 7` | `{"expires_at": "2999-01-01T00:00:00Z"}` | true | A future date is less than 7 days old. Add `and expires_at dg 0` |
| `items none (paid eq true)` | `{}` | false | With a missing list, `any`, `all` and `none` are false |
| `items all (paid eq true)` | `{"items": []}` | true | With an empty one, `all` and `none` are true |
| `!(plan eq "free")` | `{"plan": "free"}` | true | **Unknown characters are ignored**, here the `!`. Write `not` |
| `plan eq 'free'` | `{"plan": "free"}` | false | The same with single quotes: this looks for a field named `free` |

- **Go types.** A rule reads booleans, numbers, `string`, `time.Time`, `json.Number`, `map[string]any` and `[]any`. Anything else reads as empty text, without an error: a `[]string`, a struct, a pointer, or your own `type Plan string`. [Convert it first](docs/language.md#values-that-come-from-go).
- **Inside a list.** The rule in the parentheses sees only the fields of the item, not the rest of the context.
- **Exact decimals.** The four functions and `json.Number` work with exact decimals. With `rule.WithFloatMath()` they use `float64`, which is faster and [can round to another value](docs/language.md#exact-mode-and-float-mode).
- **Lenient mode.** With `rule.WithLenientMode()`, a comparison with a missing field is true, so an optional field puts no limit on a chain of `and`. [It also changes `not`, `or` and `none`](docs/lenient-mode.md).

If your rules come from `nikunjy/rules`, some of them [change their answer](docs/nikunjy-rules.md).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-in-a-service-dark.svg">
  <img src=".github/assets/section-in-a-service-light.svg" alt="In a service: rule / errors, cache, goroutines" width="100%">
</picture>

## In a service

Parse the rules when the program starts, to find the ones that are not valid:

```go
for _, text := range rules {
	if err := engine.AddQuery(text); err != nil {
		return fmt.Errorf("rule %q: %w", text, err)
	}
}
```

- **Check the error of `Evaluate` too.** The answer is then `false`, the same as a rule that did not match. After the parsing, only a decimal function or a `json.Number` can cause one, with a value that is not a valid number. [Errors have codes](docs/api.md#errors).
- **Put values in the context, not in the text.** The engine keeps every different text in memory until `ClearCache`. A text with an id inside fills it.
- **One engine serves many goroutines.** The CI runs the tests with the race detector, with 1,000 goroutines on one engine. Do not write to a context while a rule reads it.
- **Do not call `ClearCache` while another goroutine evaluates.** `Evaluate` can panic.
- **Limit the length of a rule that a user writes.** The parser has no limit.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-memory-and-speed-dark.svg">
  <img src=".github/assets/section-memory-and-speed-light.svg" alt="Memory and speed: rule / what allocates" width="100%">
</picture>

## Memory and speed

Evaluating a parsed rule does not allocate when it compares numbers, texts, booleans, and dates as text or as a number. The other cases do:

| What the rule reads | Allocations |
| --- | --- |
| A number, text or boolean, at any depth, or a list written in the rule | 0 |
| A date as RFC 3339 text, or as a number of seconds | 0 |
| A list from the context | 1 of 24 bytes, each time it is read |
| A `time.Time` | 3 |
| A `json.Number`, or a decimal function | About 20 to 32, or 0 with `WithFloatMath` |
| A text for the first time, to parse it | 19 for a short rule |

On an Apple M4 Pro with Go 1.25.0, `x eq 10` takes about 24 ns, and `round(value, 2) eq 1.23` about 670 ns with exact decimals. To measure on your machine:

```sh
go test ./... -run '^$' -bench '^(BenchmarkOptimizedEngine|BenchmarkMathModes)' -benchmem
```

[Performance](docs/performance.md) has the other numbers, and a test that counts the allocations of your own rule.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-development-dark.svg">
  <img src=".github/assets/section-development-light.svg" alt="Development: rule / test and change it" width="100%">
</picture>

## Development

| Command | What it does |
| --- | --- |
| `make test` | Runs the tests and shows the coverage |
| `make race` | The same, with the race detector |
| `make examples` | Runs the examples of [`example_test.go`](example_test.go) |
| `make fuzz` | Runs nine fuzz tests, for 48 seconds in total |
| `make bench` | Runs every benchmark |
| `make lint` | Runs `golangci-lint` and fixes what it can. The CI uses version 2.9.0 |
| `make format` | Formats the code, with the tools that `make install-tools` installs |

The CI runs the first five and the lint on each pull request to `main`. A change needs tests, and a new operator also needs its line in the [language reference](docs/language.md). Keep the paths that do not allocate as they are, and show a benchmark when you change the evaluator.

| Path | What |
| --- | --- |
| [`engine.go`](engine.go) | The public API and the cache of parsed rules |
| [`lexer.go`](lexer.go), [`parser.go`](parser.go), [`validator.go`](validator.go) | From the text to a valid tree |
| [`evaluator.go`](evaluator.go), [`decimal.go`](decimal.go), [`float_math.go`](float_math.go) | From the tree to an answer |
| [`test/`](test) | The cases that define the language, and the comparison with `nikunjy/rules` |
| [`docs/`](docs) | [Language](docs/language.md), [lenient mode](docs/lenient-mode.md), [Go API](docs/api.md), [performance](docs/performance.md), [coming from nikunjy/rules](docs/nikunjy-rules.md) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-license-dark.svg">
  <img src=".github/assets/section-license-light.svg" alt="License: rule / MIT" width="100%">
</picture>

## License

MIT. See [LICENSE](LICENSE).
