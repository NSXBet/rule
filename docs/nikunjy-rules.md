# Coming from nikunjy/rules

The language follows the one of [`nikunjy/rules`](https://github.com/nikunjy/rules), and the tests compare the two. This page lists what changes for a rule that already runs there. Everything was compared with its version 1.5.0.

## The call

Before:

```go
ok, err := rules.Evaluate(`x eq 1`, map[string]interface{}{"x": 1})
```

After:

```go
engine := rule.NewEngine() // one for the whole program
ok, err := engine.Evaluate(`x eq 1`, rule.D{"x": 1})
```

## The same in both

- `eq`, `ne`, `lt`, `le`, `gt`, `ge` between a field and a value of the same type.
- `co`, `sw`, `ew` and `eq` ignore the case of A to Z.
- `in` with a list written in the rule, when the case is the same.
- `and`, `or` and `not`, **when the rule has parentheses**.
- `pr`, and nested fields.
- A number and a text are never equal. An integer and a float can be.
- A comparison with a missing field is false.
- A `time.Time` compares as the text of its `String` method.

## Rules that change their answer

Look for these first, because neither side returns an error.

| Rule | Context | Here | nikunjy/rules | Why |
| --- | --- | --- | --- | --- |
| `x eq 1 or x eq 2 and y eq 9` | `{"x": 1, "y": 0}` | true | false | Here `and` applies before `or`. There, from left to right |
| `not a eq 1 or b eq 1` | `{"a": 1, "b": 1}` | true | false | Here `not` covers one comparison. There, the rest of the rule |
| `role in ["ADMIN"]` | `{"role": "admin"}` | true | false | Here `in` ignores the case |
| `name lt "a"` | `{"name": "A"}` | true | false | Here `lt`, `le`, `gt` and `ge` see the case |
| `name eq "É"` | `{"name": "é"}` | false | true | Here only A to Z ignore the case |
| `x eq null` | `{"x": null}` | false | true | There is no `null` here. Use `x eq ""`, or `not (x pr)` for a missing field |
| `x ne null` | `{"x": 1}` | false | true | The same. Use `x pr and x ne ""` |
| `x pr` | `{"x": null}` | true | false | Here `nil` is present |
| `x ne "a"` | `{"x": null}` | true | false | Here `nil` is an empty text |
| `age ne 1` | `{"age": "x"}` | true | false | Here a value of another type is different |
| `n in [1, 2]` | `{"n": 1.0}` | true | false | Here an integer and a float can be equal in a list too |
| `version gt 1.2.3` | `{"version": "1.10.0"}` | false | true | There are no versions here, and `1.2.3` is read as `0` |
| `text co "\n"` | `{"text": "a\nb"}` | true | false | Here `\n`, `\t` and `\r` are escapes |

## Rules that stop working

These are an error here:

| Rule | Context | Here | Write |
| --- | --- | --- | --- |
| `a EQ 1` | `{"a": 1}` | error | `a eq 1`: operators are in lowercase |
| `a > 0` | `{"a": 1}` | error | `a gt 0` |
| `a eq 1.5e2` | `{"a": 150}` | error | `a eq 150` |
| `first-name eq "Ana"` | `{"first-name": "Ana"}` | error | Rename the field. Only letters, digits and `_` |

[Reserved names](language.md#shape-of-a-rule) such as `any`, `all`, `none`, `where`, `be` and `unwrap` cannot be fields.

## Rules that stop failing

| Rule | Context | Here | nikunjy/rules |
| --- | --- | --- | --- |
| `"admin" in roles` | `{"roles": ["admin"]}` | true | error |
| `score ge limits.minimum` | `{"score": 5, "limits": {"minimum": 3}}` | true | error |
| `user.profile.age gt 18` | `{"user": "ana"}` | false | error |

If your code depends on the last error to find bad data, ask for the field with `pr`.

## Only here

Date operators, fields on both sides, `not in`, `.length`, `any`, `all`, `none`, `where`, `unwrap`, `round`, `trunc`, `floor`, `ceil`, exact decimals and lenient mode. See the [language reference](language.md).

## Check it yourself

```sh
go test ./test -v -run 'Compatibility|IncompatibleFeatures'
```

`TestDeepCompatibility` compares 22 harder cases: 17 have the same answer, and 5 are the differences that it expects. These tests fail when a difference is not on their list. They do not cover every line of this page.
