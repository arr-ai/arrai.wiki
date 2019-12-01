TODO: Implement the language as described below.

## Arrai language design notes

Arrai is a data transformation language based on a very simple type system.

### Type system

- A **value** is one of the following:
    - A **number** is any element of the set of complex numbers, ℂ, including ±∞ and ±∞i.
    - A **tuple** is a partial function from zero or more names to values.
        - Informally, a tuple is a name-to-value dictionary, aka map.
    - A **set** is a predicate over values.
        - Informally, a set represents the commonsense notion of a set of
          values, and thus determines, for any value, whether it is a member of
          the set or not.

(In case you were wondering, there are no:

- structs, classes, objects
- pointers, references, handles
- methods, functions, lambdas
- Booleans, strings, arrays
- null, void, nil, None)

#### Examples

- Numbers:
    - `0`, `1`, `2`, `3`, `-100`, `∞`
    - `1.1`, `1.23e9`, `-3.14159`
    - `1i`, `4+5i`, `-3-4e9i`, `∞i`
    - `'A'` (= 65), `'😀'` (= 128512)

- Tuples:
    - The empty tuple: `()`
    - Single item: `(a:42)`
    - Complex: `(a:42, b:56)`
    - Weird names: `("size-limit": 42)`
    - Nested: `(a: (q: 1), b: (r: 2, s: 3))`
    - Avoid stuttering when copying long names: `(:isValidCustomerEntry)` (equivalent to `(isValidCustomerEntry: isValidCustomerEntry)`.

- Sets:
    - The empty set: `{}`, `false`
    - The set containing the empty tuple: `{()}`, `true`
    - The set containing the empty set: `{{}}`, `null`
    - Simple sets: `{1, 2, 3, { a: 4 }}` = `{3, { a: 4 }, 1, 2}`
    - Nested sets: `{{1, 2, 4, 8}, {0, 2, {4, 6}}}`
    - Compound sets: `{1, { a: {2, 3}, b: 42 }}`

Didn't we say there were no Booleans or null? That's right. `false` and
`true` are nothing more than aliases for `{}` and `{()}`, respectively.

`null` exists for JSON compatibility, and is frankly a bit of a hack, since it
doesn't behave the way nulls are traditionally expected to behave. Moreover,
`{{}}` was a somewhat arbitrary value, and was chosen merely because it is the
simplest value after `{}` and `{()}` that does not represent a JSON value.

## Special tuples

Tuples are tuples. There are no special kinds of tuples. However, there are
certain tuples that behave very much like types found in other languages and
have corresponding syntactic sugar to make Arrai feel a bit more like home:

- XML: `{@xml: ["h1", (width: 100), "Hello ", ["b", "world"], "!"] }`
    - Sugar: `<h1 width=100>Hello <b>world</b>!</h1>`

### Built-in sets

Several sets are defined by the language:

- `value`, `number`, `tuple`, `set`: The sets of all values, numbers, tuples
  and sets, respectively.
- `(int|uint)\d*`, `real`, `imag`, `float(32|64)`: Various number sets
- `array`: The set of all array-like sets (see *Special sets*, below)
- `string`: The set of all string-like sets (see *Special sets*, below)

### Special sets

Like tuples, sets are sets, and there are no special kinds of sets. However,
here too we have sets that feel like types from other languages:

- Relations (think "tables"): `{(a:1, b:2), (a:3, b:4)}`
    - Sugar: `{|a,b| |1,2| |3,4|}`

- Arrays: `{|@,@item| |0,42| |2,100| |1,56|}`
    - Sugar: `[42, 56, 100]`

- Strings: `{|@,@char| |0,72| |1,101| |2,108| |3,108| |4,111| |5,33| ]`
    - Sugar: `"Hello!"`

- Functions: `{|@,@out| |2,4| |3,9| |4,16|}`
    - Sugar: `\x<:{|2,3,4|} x^2` (more on this syntax later…)
    - Usage: `let f = \x<:{|2,3,4|} x^2; f(3)  // evaluates to 9`
    - A simpler form without the parameter constraint: `\x x^2`.
    - In fact, any binary relation with an `@` attribute can be called as a
      function and will return the value from the other attribute of the matching tuple.
        - This includes arrays and strings:
            - `[1, 1, 2, 3, 5, 8](4)` = `5`
            - `"WORLD"(2)` = `82` ('R')

- Regexes are functions that take strings and return relations, e.g.:

  ```
  /(['"])(\w+)\1/("The 'dog' barked at \"John\".") = [
    |match, submatch, index, text       |
    +-----+---------+------+------------+
    |0    , 0       , 4    , "'dog'"    |
    |0    , 1       , 4    , "'"        |
    |0    , 2       , 5    , "dog"      |
    |1    , 0       , 4    , "\"John\"" |
    |1    , 1       , 4    , "\""       |
    |1    , 2       , 5    , "John"     |
  ]
  ```

### Expressions

- Tuple constructor: `(c1, c2, ...)`. Each component is one of:
    - `attr: e`
    - `(e1): e2`, where e1 evaluates to a string naming an attribute
    - `:attr`
    - `:.attr`
    - `let v = e`
- Math: `a + b`, `a - b`, `a * b`, `a / b`, `a // b`, `a % b`, `a ^ b` (power)
- Value (in)equality: `a = b`, `a != b`
- Real-number inequality: `a < b`, `a <= b`, `a > b`, `a >= b`
- Set membership:
    - `a <: b`: element
    - `a !<: b`: not element
- Set/tuple inequality (`<=` = subset, `>=` = superset; for tuples, `a <= b` iff `a` equals a projection of `b`):
    - `a < b`
    - `a <= b`
    - `a > b`
    - `a >= b`
    - `a <> b`
    - `a <>= b`
    - `a !< b`
    - `a !<= b`
    - `a !> b`
    - `a !>= b`
    - `a !<> b`
    - `a !<>= b`
- Set operators:
    - `a & b`: intersection
    - `a | b`: union
    - `a - b`: difference
    - `a ~ b`: symmetric difference
    - `^a`: power set (the set of all subsets of `a`)
- Tuple attribute: `e.b` is the value of attr in `e`.
- The only value in a set: `e!` (expects `count(e) == 1`)
- In the following definitions, `tve` (short for target-value expression) can be one of:
    - An expression, e.g.: `1 + .`, where `.` is bound to a target value.
    - A function literal, e.g.: `\x 2^x`. The named parameter (`x` in the example) is bound to a target value.
    - What "target value" means is context-specific, as explained below.
- Restriction: `e [ tve ]` equals all `v` such that `v <: e` and `tve` is true (with `v` as the target value)
- Transform:
    - `e -> tve`: The value of `tve` with `e` as the target value.
        - `(a:1, b:2) -> .a + .b` evaluates to 3.
    - `e => tve`: The set of values of `tve` evaluated with each element of `e` as the target value.
        - `{1, 2, 3, 4} -> .^2` evaluates to `{1, 4, 9, 16}`.
    - `e >> tve`: The sequence of values of `tve` evaluated with each item of sequence `e` as the target value. Preserves order.
        - For arrays, equivalent to `e => (:.@, @item: .@item -> tve)`
        - In the general case, equivalent to `e => (:.@, let item = (attrs(.) - {|"@"|})!, (item): .(item) -> tve)`
- Join:
    - In the following expressions, `a` and `b` are relations with attributes `x`, `y` and `y`, `z`, respectively. In the general case, `x`, `y` and `z` represent the attributes unique to a, common to both, and unique to b, respectively. Any combination of these attributes may be the empty set.
    - The base case, `a <&> b`, evaluates to all `{x, y, z}` such that `{x, y} <: a` and `{y, z} <: b`.
    - Additional cases are formed by replacing parts of the base operator with `-`.
        - Replacing `<` with `-` excludes `x` from the result.
        - Replacing `&` with `-` excludes `y` from the result.
        - Replacing `>` with `-` excludes `z` from the result.
        - All combinations of replacements are valid, producing 8 operator in all, including the base case.
    - `<&>`: `(:x, :y, :z)` (`a` join `b`)
    - `<&-`: `(:x, :y)` (find tuples in `a` with matching tuples in `b`, aka "`a` with matching `b`")
    - `<->`: `(:x, :z)` (excluding the joining attribute models composition, akin to `a(b(x))`)
    - `-&>`: `(:y, :z)` (from tuples in `a` find matching tuples in `b`, aka "`a` to matching `b`")
    - `<--`: `(:x)` (domain of `a <-> b`)
    - `-&-`: `(:y)` (domain(a) ∩ codomain(b))
    - `-->`: `(:z)` (codomain of `a <-> b`)
    - `---`: `()` (`a <&> b != {}`)
- Relational Union:
    - `a <|> b` evaluates to all `(:x)` such that `(:x) <: a or (:x) <: b`. `a` and `b` must have the same attributes.
    - `a -|- b` evaluates to all `(:x)` such that `(:x) <: a or (:x) <: b`.
- Relational Complement:
    - `~a` evaluates to all (:x, :y) such that `(:x, :y) !<: `a`. The result is usually uncountable. This operator is normally used in conjunction with other operators, e.g.: `~a -&> b` evaluates to all tuples in `b` without matching tuples in `a`.
- Relational symmetric difference: `a xor b` evaluates to all `(:x)` such that `((:x) <: a) != ((:x) <: b)`. `a` and `b` must share the same attributes.

TODO: more ops

### Let bindings

TODO

### Operator overloading

TODO
