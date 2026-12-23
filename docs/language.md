# Rule language

The complete reference of what a rule can say, and what it answers. The [README](../README.md) has the short version.

Tables with a **Context** column show the data as JSON. In Go it is a `rule.D`, another name for `map[string]any`.

- [Shape of a rule](#shape-of-a-rule)
- [Values that come from Go](#values-that-come-from-go)
- [Missing fields and nil](#missing-fields-and-nil)
- [Equality](#equality)
- [Order](#order)
- [Text](#text)
- [Membership](#membership)
- [Presence](#presence)
- [Logic](#logic)
- [Dates](#dates)
- [Lists](#lists)
- [Counting inside wrappers with unwrap](#counting-inside-wrappers-with-unwrap)
- [Decimal functions](#decimal-functions)
- [Large integers](#large-integers)

## Shape of a rule

A rule is one expression. Its answer is `true` or `false`.

```text
(user.age ge 18 and user.status eq "active") and
(user.role in ["premium", "enterprise"] or user.country eq "US")
```

| Part | How to write it |
| --- | --- |
| Text | In double quotes: `"active"`. The escapes are `\"`, `\\`, `\n`, `\t` and `\r` |
| Number | `10`, `-2.5`. No exponent, no leading `+`, and a digit before the point: `0.5` |
| Boolean | `true`, `false` |
| List | `[1, "a", true]`. Only text, numbers and booleans, and no comma at the end |
| Field | `age`, `user.profile.age`. Letters, digits and `_`, and not a digit first |
| Group | `( )` |

A comparison can have a field on each side, at any depth: `user.score ge limits.minimum`. A rule can also be a single value, and its answer is then its truth: `false`, `0`, empty text, `nil`, a missing field, an object and a list are false.

| Rule | Context | Result |
| --- | --- | --- |
| `active` | `{"active": true}` | true |
| `active` | `{"active": 0}` | false |
| `items` | `{"items": [1]}` | false |
| `items.length` | `{"items": [1]}` | true |
| `config.settings.max eq system.limits.ceiling` | `{"config": {"settings": {"max": 20}}, "system": {"limits": {"ceiling": 20}}}` | true |

These names are operators or literals, in lowercase, and cannot be the name of a field, not even after a dot:

`eq` `ne` `lt` `le` `gt` `ge` `co` `sw` `ew` `in` `pr` `dq` `dn` `be` `bq` `af` `aq` `dl` `dg` `and` `or` `not` `any` `all` `none` `where` `unwrap` `true` `false`

There is no arithmetic, no comment, no index such as `items[0]`, and no way to quote the name of a field. A field called `first-name` is out of reach: rename it in the context.

### Characters that are ignored

**The engine ignores a character that it does not know, without an error.** The rest of the rule still runs, and it can mean something else.

| Rule | Context | Result | It is read as |
| --- | --- | --- | --- |
| `!(plan eq "free")` | `{"plan": "free"}` | true | `(plan eq "free")` |
| `!active` | `{"active": true}` | true | `active` |
| `plan eq 'free'` | `{"plan": "free"}` | false | `plan eq free`, a comparison of two fields |
| `price eq - 5` | `{"price": 5}` | true | `price eq 5` |
| `price eq $5` | `{"price": 5}` | true | `price eq 5` |

Write `not`, double quotes, and `-5` without a space. In most other cases the rest of the rule is not valid, and you get an error:

| Rule | Context | Result |
| --- | --- | --- |
| `price < 5` | `{"price": 1}` | error |
| `price = 5` | `{"price": 5}` | error |
| `a eq 1 && b eq 1` | `{"a": 1, "b": 1}` | error |
| `a eq 1 AND b eq 1` | `{"a": 1, "b": 1}` | error |

A number with two points, such as `1.2.3`, is also accepted, and it is read as `0`. Put versions in quotes, and compare them only for equality.

## Values that come from Go

| Go value | What the rule sees |
| --- | --- |
| `bool` | Boolean |
| `int`, `int8` to `int64`, `uint`, `uint8` to `uint64` | Number. See [large integers](#large-integers) |
| `float32`, `float64` | Number, in binary floating point |
| `json.Number` | Exact decimal number |
| `string` | Text |
| `time.Time` | A date for the [date operators](#dates). For the others, the text of its `String` method |
| `map[string]any`, `rule.D` | Object. Its fields are reached with a dot. The object itself reads as empty text |
| `[]any` | List |
| `nil` | Empty text |
| Anything else | **Empty text, without an error** |

"Anything else" includes `[]string`, `[]rule.D`, `map[string]string`, structs, pointers, `time.Duration`, and your own types such as `type Status string`. Convert them before you build the context:

```go
type Status string

status, tags := Status("active"), []string{"new", "sale"}

list := make([]any, len(tags))
for i, tag := range tags {
	list[i] = tag
}

data := rule.D{"status": string(status), "tags": list}
engine.Evaluate(`status eq "active" and "sale" in tags`, data) // true

engine.Evaluate(`status eq "active"`, rule.D{"status": status}) // false
engine.Evaluate(`"sale" in tags`, rule.D{"tags": tags})         // false
```

What `json.Unmarshal` writes in a `map[string]any` needs no conversion.

## Missing fields and nil

A field is missing when its key is not in the map, or when something on its path is not an object. By default, a comparison with a missing field is false, with every operator. [Lenient mode](lenient-mode.md) makes it true.

| Rule | Context | Result | Why |
| --- | --- | --- | --- |
| `plan eq "free"` | `{}` | false | |
| `plan ne "free"` | `{}` | false | `ne` is a comparison too |
| `plan not in ["free"]` | `{}` | false | So is `not in` |
| `not (plan eq "free")` | `{}` | true | `not` turns the false around |
| `not (plan in ["free"])` | `{}` | true | The same |
| `user.plan eq "free"` | `{"user": "ana"}` | false | `user` is text, so it has no fields |
| `a eq b` | `{}` | false | Both are missing |

`nil`, which is `null` in JSON, is not missing. It reads as empty text:

| Rule | Context | Result |
| --- | --- | --- |
| `phone pr` | `{"phone": null}` | true |
| `phone eq ""` | `{"phone": null}` | true |
| `phone ne "555"` | `{"phone": null}` | true |
| `phone eq 0` | `{"phone": null}` | false |
| `phone lt "a"` | `{"phone": null}` | true |
| `phone eq null` | `{"phone": null}` | false |

The last one is false because the language has no `null`: the word is a field named `null`, which is missing.

## Equality

| Operator | Meaning |
| --- | --- |
| `eq`, `==` | Equal |
| `ne`, `!=` | Not equal |

| Rule | Context | Result | Why |
| --- | --- | --- | --- |
| `age eq 25` | `{"age": 25}` | true | |
| `age == 25.0` | `{"age": 25}` | true | An integer and a float compare as numbers |
| `age eq "25"` | `{"age": 25}` | false | A number and a text are never equal |
| `age ne "25"` | `{"age": 25}` | true | |
| `flag eq 1` | `{"flag": true}` | false | Nor a boolean and a number |
| `status eq "ACTIVE"` | `{"status": "active"}` | true | Text ignores the case of A to Z |
| `city eq "SÃO PAULO"` | `{"city": "são paulo"}` | false | Other letters must match exactly |
| `a eq b` | `{"a": [1], "b": [1]}` | false | Lists are never equal |
| `a ne b` | `{"a": [1], "b": [1]}` | true | |

## Order

| Operator | Meaning |
| --- | --- |
| `lt` | Less than |
| `le` | Less than or equal |
| `gt` | Greater than |
| `ge` | Greater than or equal |

Two numbers compare as numbers. Two texts compare byte by byte, and here the case counts. Any other pair is false. The symbols `<` and `>` are not operators.

| Rule | Context | Result | Why |
| --- | --- | --- | --- |
| `price lt 100` | `{"price": 99.99}` | true | |
| `rating ge 4.5` | `{"rating": 4.8}` | true | |
| `age gt "18"` | `{"age": 25}` | false | A number and a text |
| `size gt "9"` | `{"size": "10"}` | false | As text, `1` comes before `9` |
| `name lt "a"` | `{"name": "Zoe"}` | true | Capital letters come first |

## Text

| Operator | Meaning |
| --- | --- |
| `co` | Contains |
| `sw` | Starts with |
| `ew` | Ends with |

They ignore the case of A to Z, like `eq`. A number or a boolean that comes from a field is read as text first. A number or a boolean written in the rule is an error.

| Rule | Context | Result | Why |
| --- | --- | --- | --- |
| `name co "john"` | `{"name": "John Doe"}` | true | |
| `email sw "admin"` | `{"email": "admin@example.com"}` | true | |
| `domain ew ".com"` | `{"domain": "example.com"}` | true | |
| `name co ""` | `{"name": "John"}` | true | Every text contains the empty one |
| `code sw "15"` | `{"code": 1500}` | true | The number is read as `1500` |
| `code sw 15` | `{"code": 1500}` | error | The rule needs `"15"` |
| `tags co "vip"` | `{"tags": ["vip"]}` | false | For a list, use `"vip" in tags` |

## Membership

| Operator | Meaning |
| --- | --- |
| `in` | One value is in a list |
| `not in` | It is not |

The value goes on the left and the list on the right. The list is written in the rule or comes from a field. Its items compare like `eq`.

| Rule | Context | Result | Why |
| --- | --- | --- | --- |
| `role in ["admin", "editor"]` | `{"role": "Admin"}` | true | Ignores case, like `eq` |
| `"red" in colors` | `{"colors": ["red", "green"]}` | true | |
| `role not in ["admin"]` | `{"role": "guest"}` | true | |
| `count in ["1"]` | `{"count": 1}` | false | A number and a text |
| `roles in ["admin"]` | `{"roles": ["admin"]}` | false | **A list on the left is never in a list** |
| `"admin" in roles or "editor" in roles` | `{"roles": ["admin"]}` | true | How to ask it |
| `role in allowed` | `{"role": "a", "allowed": "a"}` | false | The right side is not a list |
| `role not in allowed` | `{"role": "a", "allowed": "a"}` | true | The same, turned around |
| `role in "admin"` | `{"role": "admin"}` | error | The rule itself has no list |

## Presence

`pr` is true when the field exists, even with `nil`, `0` or an empty text.

| Rule | Context | Result | Why |
| --- | --- | --- | --- |
| `user.email pr` | `{"user": {"email": "a@example.com"}}` | true | |
| `user.phone pr` | `{"user": {"email": "a@example.com"}}` | false | |
| `phone pr and phone ne ""` | `{"phone": null}` | false | How to ask for a value that is not empty |
| `items.length pr` | `{"items": [1]}` | false | `length` is not a field. Use `items pr` |

## Logic

`not` applies first, then `and`, then `or`. A `not` without parentheses covers only the comparison that follows it.

| Rule | Context | Result | It is read as |
| --- | --- | --- | --- |
| `a eq 1 or a eq 2 and b eq 9` | `{"a": 1, "b": 0}` | true | `a eq 1 or (a eq 2 and b eq 9)` |
| `not a eq 1 or b eq 1` | `{"a": 1, "b": 1}` | true | `(not (a eq 1)) or b eq 1` |

`and` and `or` run from left to right and stop as soon as the answer is known. An error on the right side does not happen when the left side already decides:

| Rule | Context | Result |
| --- | --- | --- |
| `total pr and round(total, 0) ge 5` | `{}` | false |
| `kind eq "n" and round(total, 0) ge 5` | `{"kind": "t", "total": "x"}` | false |
| `kind eq "t" and round(total, 0) ge 5` | `{"kind": "t", "total": "x"}` | error |

## Dates

| Operator | Meaning |
| --- | --- |
| `dq` | The same moment |
| `dn` | Not the same moment |
| `be`, `bq` | Before. Before or the same |
| `af`, `aq` | After. After or the same |
| `dl` | The date is less than N days old |
| `dg` | The date is more than N days old |

A date is one of these:

- A `time.Time` in the context.
- An RFC 3339 text, with the time and the zone: `"2026-01-01T00:00:00Z"`, `"2026-01-01T09:30:00-03:00"`.
- The number of **seconds** since 1970, as a number or as text. A fraction is cut.

Everything is compared in UTC. Anything else is not a date, and the answer is false, except for `dn`, which is true.

| Rule | Context | Result | Why |
| --- | --- | --- | --- |
| `created_at af "2024-01-01T00:00:00Z"` | `{"created_at": "2024-07-09T22:12:00Z"}` | true | |
| `updated_at be 1720558400` | `{"updated_at": 1720558320}` | true | |
| `a dq b` | `{"a": "2024-01-01T15:00:00-05:00", "b": "2024-01-01T20:00:00Z"}` | true | The same moment in two zones |
| `a eq b` | `{"a": "2024-01-01T15:00:00-05:00", "b": "2024-01-01T20:00:00Z"}` | false | `eq` compares the texts |
| `day af "2024-01-01"` | `{"day": "2024-07-09T22:12:00Z"}` | false | A day without a time is not a date |
| `day dn "2024-01-01"` | `{"day": "2024-01-01T00:00:00Z"}` | true | `dn` is true when a side is not a date |
| `sent_at be "2030-01-01T00:00:00Z"` | `{"sent_at": 1720558320000}` | false | Milliseconds are read as seconds, thousands of years ahead |

Use `eq` and `lt` on dates only when every text has the same format and the same zone.

### Age in days

`dl` and `dg` subtract the date from the current time of the machine, in days of 24 hours. The number can have a fraction, be negative, or come from a field.

```go
now := time.Now()

engine.Evaluate(`last_login dl 30`, rule.D{"last_login": now.AddDate(0, 0, -10)}) // true
engine.Evaluate(`last_login dl 1.5`, rule.D{"last_login": now.Add(-30 * time.Hour)}) // true
engine.Evaluate(`created_at dg 365`, rule.D{"created_at": now.AddDate(-2, 0, 0)}) // true
```

**A date in the future has a negative age, so every `dl` with a positive number is true for it.** Add `dg` to set the other limit:

```go
nextYear := rule.D{"expires_at": now.AddDate(1, 0, 0)}
inThreeDays := rule.D{"expires_at": now.AddDate(0, 0, 3)}

engine.Evaluate(`expires_at dl 7`, nextYear) // true

// Expires in the next 7 days
engine.Evaluate(`expires_at dg -7 and expires_at dl 0`, nextYear)    // false
engine.Evaluate(`expires_at dg -7 and expires_at dl 0`, inThreeDays) // true

// Happened in the last 7 days
engine.Evaluate(`paid_at dl 7 and paid_at dg 0`, rule.D{"paid_at": now.AddDate(0, 0, -3)}) // true
```

The resolution is one second. A date with an age of exactly N days is in neither `dl` nor `dg`.

## Lists

A list is a `[]any`. `any`, `all`, `none` and `where` need objects inside it.

| Form | Meaning |
| --- | --- |
| `items.length ge 3` | The number of items |
| `items any (<rule>)` | At least one item matches |
| `items all (<rule>)` | Every item matches |
| `items none (<rule>)` | No item matches |
| `items where (<rule>).length ge 3` | The number of items that match |
| `items where (<rule>) any (<rule>)` | At least one item that passes the first rule passes the second. `all` and `none` work the same way |

| Rule | Context | Result | Why |
| --- | --- | --- | --- |
| `items.length ge 2` | `{"items": [1, 2]}` | true | |
| `items any (price gt 100)` | `{"items": [{"price": 50}, {"price": 150}]}` | true | |
| `items all (price gt 100)` | `{"items": [{"price": 50}, {"price": 150}]}` | false | |
| `items none (price gt 200)` | `{"items": [{"price": 50}, {"price": 150}]}` | true | |
| `items where (price gt 40).length eq 2` | `{"items": [{"price": 50}, {"price": 150}]}` | true | |
| `items where (price gt 100) all (paid eq true)` | `{"items": [{"price": 50, "paid": false}, {"price": 150, "paid": true}]}` | true | The first item does not count |
| `orders any (items any (price gt 100))` | `{"orders": [{"items": [{"price": 150}]}]}` | true | Lists inside lists |

### Empty, missing and mixed lists

| Rule | Context | Result | Why |
| --- | --- | --- | --- |
| `items any (paid eq true)` | `{"items": []}` | false | |
| `items all (paid eq true)` | `{"items": []}` | true | Nothing in it fails the rule |
| `items none (paid eq true)` | `{"items": []}` | true | |
| `items none (paid eq true)` | `{}` | false | **With a missing list, all three are false** |
| `items all (paid eq true)` | `{}` | false | |
| `items where (paid eq true).length eq 0` | `{}` | true | But the count is 0 |
| `items.length eq 0` | `{}` | false | And `.length` of a missing list is missing |
| `items any (price gt 1)` | `{"items": [5, {"price": 2}]}` | true | `any`, `none` and `where` skip what is not an object |
| `items all (price gt 1)` | `{"items": [5, {"price": 2}]}` | false | `all` does not |
| `name.length eq 4` | `{"name": "John"}` | false | `.length` is only for lists |

### What the inner rule sees

Inside the parentheses, the fields are those of one item. The rest of the context is not visible:

| Rule | Context | Result | Why |
| --- | --- | --- | --- |
| `items any (price gt limit)` | `{"limit": 10, "items": [{"price": 50}]}` | false | `limit` is missing inside the item |
| `items any (price gt limit)` | `{"items": [{"price": 50, "limit": 10}]}` | true | |

### Limits of where

- `where` needs `.length`, `any`, `all` or `none` after it. It does not return a list.
- It does not repeat: use `where (a and b)`, not `where (a) where (b)`.
- On the right side of a comparison, the count needs parentheses: `2 le (items where (paid eq true).length)`.

| Rule | Context | Result |
| --- | --- | --- |
| `items where (paid eq true)` | `{"items": []}` | error |
| `items where (paid eq true) where (price gt 1).length eq 0` | `{"items": []}` | error |
| `0 eq items where (paid eq true).length` | `{"items": []}` | error |
| `0 eq (items where (paid eq true).length)` | `{"items": []}` | true |

## Counting inside wrappers with unwrap

`<list> unwrap <field> where (<rule>).length` counts in a list where some items are wrappers, which hold other items in a field. A wrapper is replaced by its children. An item without that field counts as itself.

```mermaid
flowchart LR
    root["Item without the field"] --> predicate["where rule"]
    wrapper["Item with the field"] --> first["First child"]
    wrapper --> second["Second child"]
    first --> predicate
    second --> predicate
    predicate --> count["Number of matches"]
```

```go
cart := rule.D{"items": []any{
	rule.D{"id": "root", "score": 10},
	rule.D{"id": "wrapper-a", "score": 100, "children": []any{
		rule.D{"id": "child-a", "score": 20},
		rule.D{"id": "child-b", "score": 5},
	}},
	rule.D{"id": "wrapper-b", "score": 100, "children": []any{
		rule.D{"id": "child-c", "score": 30},
	}},
}}

engine.Evaluate(`items unwrap children where (true).length eq 4`, cart)        // true
engine.Evaluate(`items unwrap children where (score ge 10).length eq 3`, cart) // true
engine.Evaluate(`items unwrap children where (score ge 50).length eq 0`, cart) // true
```

The rule sees `root`, `child-a`, `child-b` and `child-c`. It never sees a wrapper, not even one that would match.

- **One level.** A child that has its own `children` counts as itself.
- **No inheritance.** A child does not get a missing field from its wrapper.
- **No deduplication.** Two items with the same `id` count twice.
- **The field decides.** A wrapper with an empty list, `nil` or a wrong value in the field is still a wrapper, and adds nothing.
- **Wrong shapes are skipped in silence.** Only objects inside a `[]any` count. Validate the shape of the data before a count decides something important.
- The list can be nested, such as `data.items`. The field is one name, not a path.
- Only `where (...).length` can follow. `any`, `all` and `none` cannot.
- The context is not changed.
- The time grows with the number of items and children. Limit both when the data comes from outside.

In strict mode, a child without a field that the rule compares does not match. In lenient mode it can. Ask for the fields when you need them: `score pr and status pr and score ge 10 and status eq "active"`.

## Decimal functions

| Function | What it does | Example that is true |
| --- | --- | --- |
| `round(value, places)` | Rounds. Half goes away from zero | `round(1.005, 2) eq 1.01` |
| `trunc(value, places)` | Cuts the other digits | `trunc(-1.239, 2) eq -1.23` |
| `floor(value)` | Rounds down | `floor(-1.2) eq -2` |
| `ceil(value)` | Rounds up | `ceil(-1.2) eq -1` |

`places` is a number written in the rule, from 0 to 1000. A function returns a number, not a text with zeros at the end. It can go on either side of a comparison, inside another function, on the left of `in`, and inside the rule of a list.

| Rule | Context | Result | Why |
| --- | --- | --- | --- |
| `round(round(price, 2), 1) eq 1.3` | `{"price": 1.25}` | true | |
| `ceil(a) eq floor(b)` | `{"a": 1.2, "b": 2.9}` | true | |
| `floor(price) in [1, 2]` | `{"price": 1.9}` | true | |
| `items any (round(price, 1) eq 1.1)` | `{"items": [{"price": 1.05}]}` | true | |
| `round(price, 2) eq 1` | `{}` | false | A missing field follows the [usual rule](#missing-fields-and-nil) |
| `round(price, 2) eq 1` | `{"price": null}` | error | `nil` is not a number |
| `round(price, 2) eq 1` | `{"price": "1"}` | error | Nor is a text |
| `round(price, 2) eq "1"` | `{"price": 1}` | false | A number and a text |
| `round(price, digits) eq 1` | `{"price": 1, "digits": 2}` | error | `places` must be in the rule |
| `round(price, 1) co "1"` | `{"price": 1}` | error | The text and date operators do not take a function |

### Exact mode and float mode

By default the functions work with exact decimals, from `math/big`. A `json.Number` is also exact, with or without a function. A `float64` becomes the shortest decimal that identifies it, so `1.005` is 1.005. What was lost before the evaluation does not come back.

```go
data := rule.D{"amount": json.Number("9007199254740993.125")}
engine.Evaluate(`round(amount, 2) eq 9007199254740993.13`, data) // true
```

To keep the decimals of a JSON document, decode it with `json.Decoder` and `UseNumber`. A comparison of two `float64` without a function is still a binary one:

| Rule | Context | Result |
| --- | --- | --- |
| `total eq 0.3` | `{"total": 0.30000000000000004}` | false |
| `round(total, 2) eq 0.3` | `{"total": 0.30000000000000004}` | true |

`WithFloatMath` changes the functions and `json.Number` to `float64`. It [does not allocate](performance.md#allocations), and it can be wrong at the limit between two decimals:

```go
exact := rule.NewEngine()
float := rule.NewEngineWithOptions(rule.WithFloatMath())

exact.Evaluate(`round(1.005, 2) eq 1.01`, nil) // true
float.Evaluate(`round(1.005, 2) eq 1.01`, nil) // false
float.Evaluate(`round(1.005, 2) eq 1`, nil)    // true
```

Use the default when the rounding decides money or access.

In float mode, `json.Number` values lose what does not fit in a `float64`, even without a function. A number that is too large, or a `places` above 308, is the error `ErrFloatMathOverflow`. A number that is too small becomes zero.

### Limits of exact numbers

- A `json.Number` has at most 10,000 characters, and an exponent from -10,000 to 10,000. Another value, or a text that is not a decimal such as `1/2`, `0x10` or `NaN`, is the error `ErrInvalidDecimal`. This happens when the rule reads the value, but not with `pr`.
- `NaN` and infinity are the same error inside a function.
- The text and date operators read a `json.Number` as a `float64`: `json.Number("1.50")` is the text `1.5`.
- Zero is always the text `0`, also when it is negative.

## Large integers

A `float64` holds every integer up to 2^53, which is 9007199254740992. Above it:

| What you compare | What happens |
| --- | --- |
| `int64` with `int64`, or with a larger integer written in the rule | Exact |
| `int64` with a `float64`, or with exactly `9007199254740992` in the rule | As `float64`: neighbours can be equal |
| `uint64` with an integer | **Wrong.** Two values above 2^53 are always equal, and none is equal to the integer in the rule |
| `json.Number` with anything | Exact |
| A `float64` from `json.Unmarshal` | The digits were lost in the decoding. Use `UseNumber` |

For a `uint64` above 2^53, pass `json.Number(strconv.FormatUint(value, 10))`.

**An integer above 2^53 in quotes is read as a number, not as text.** A long identifier that is text in the context does not match it:

| Rule | Context | Result |
| --- | --- | --- |
| `id eq "9007199254740993"` | `{"id": "9007199254740993"}` | false |
| `id in ["9007199254740993"]` | `{"id": "9007199254740993"}` | false |
| `id eq "ID-9007199254740993"` | `{"id": "ID-9007199254740993"}` | true |
| `id eq wanted` | `{"id": "9007199254740993", "wanted": "9007199254740993"}` | true |
| `id in ids` | `{"id": "9007199254740993", "ids": ["9007199254740993"]}` | true |

Put the identifier in the context, as in the last two lines. The same happens to a quoted integer below -2^53. One that does not fit in an `int64` stays text.
