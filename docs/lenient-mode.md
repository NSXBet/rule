# Lenient mode

By default the engine is **strict**: a comparison with a missing field is false. In **lenient** mode it is true, so a field that you do not have puts no limit on a chain of `and`.

```go
strict := rule.NewEngine()
lenient := rule.NewEngineWithOptions(rule.WithLenientMode())

none := rule.D{}
strict.Evaluate(`age eq 18`, none)  // false
lenient.Evaluate(`age eq 18`, none) // true

// A field that is present still counts
pending := rule.D{"status": "pending"}
lenient.Evaluate(`age eq 18 and status eq "settled"`, pending) // false
```

The mode belongs to the engine and applies to every rule that it evaluates. Use two engines when you need both.

## What changes

| Rule | Context | Strict | Lenient |
| --- | --- | --- | --- |
| `age eq 18` | `{}` | false | true |
| `age ne 18` | `{}` | false | true |
| `age lt 18` | `{}` | false | true |
| `name co "a"` | `{}` | false | true |
| `role in ["admin"]` | `{}` | false | true |
| `role not in ["admin"]` | `{}` | false | true |
| `created_at dl 30` | `{}` | false | true |
| `created_at be "2024-01-01T00:00:00Z"` | `{}` | false | true |
| `round(total, 2) eq 1` | `{}` | false | true |
| `a eq b` | `{}` | false | true |
| `items.length gt 3` | `{}` | false | true |

## What does not change

| Rule | Context | Strict | Lenient | Why |
| --- | --- | --- | --- | --- |
| `age pr` | `{}` | false | false | `pr` asks for the field itself |
| `active` | `{}` | false | false | A field alone is not a comparison |
| `items any (price gt 1)` | `{}` | false | false | A missing list is false for `any`, `all` and `none` |
| `items none (price gt 1)` | `{}` | false | false | |
| `items where (price gt 1).length eq 0` | `{}` | true | true | The count is 0, not missing |
| `phone eq "555"` | `{"phone": null}` | false | false | `nil` is not missing |
| `age eq "18"` | `{"age": 18}` | false | false | Different types are not missing |

## Where it turns around

A missing field is neutral only between `and`. In these places it decides the answer:

| Rule | Context | Strict | Lenient |
| --- | --- | --- | --- |
| `not (age eq 18)` | `{}` | true | false |
| `age eq 18 or vip eq true` | `{"vip": false}` | false | true |
| `items none (blocked eq true)` | `{"items": [{}]}` | true | false |
| `items all (paid eq true)` | `{"items": [{}]}` | false | true |

For rules with `not`, `or` or `none`, prefer the strict mode, or ask for the field first: `age pr and age eq 18`.

**A misspelled field is also a missing one.** In lenient mode, `stauts eq "blocked"` is always true. So is a comparison with a text in single quotes, because the engine [ignores the quotes](language.md#characters-that-are-ignored) and looks for a field:

| Rule | Context | Strict | Lenient |
| --- | --- | --- | --- |
| `status eq 'blocked'` | `{"status": "active"}` | false | true |

The mode is one flag that the engine reads when a field is missing. It adds no allocation.
