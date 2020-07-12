This page attempts to describe, in detail, the syntax and expected behaviour of the ok language.

**Note: This page needs a lot of work to cleanup and finalize the specification**. You should not expect details here to be permanent before v1.0.0.

Arrays
------

Arrays are an ordered sequence of values.

- An array can contain zero elements.
- An array type is indicated by a prefix of `[]`.

Built-in Functions
------------------

- `len(any)` - Return the number of elements in an array or map.
- `print(...any)` - Prints a single line with each argument separated by a space.

Comments
--------

Comments begin with `//` and are terminated by a new line. Comments can exist on
the same line as code:

```
// This is a comment.
print("Hi") // Also a comment
```

Control Flow
------------

### If/Else

1. `if <condition> { <true statements> }`
2. `if <condition> { <true statements> } else { <false statements> }`

Where:

- `true statements` and `false statements` may contain zero or more statements.
- `true statements` is only executed if `condition` is `true`.
- `false statements` is only executed if `condition` is `false`.
- If `false statements` is not present and the `condition` evaluates to `false`
then no statements are executed.
- `condition` is only evaluated once.
- `condition` must be of type `bool`.

### For

1. `for { <statements> }`
2. `for <condition> { <statements> }`
3. `for <init>; <condition>; <next> { <statements> }`

Where:

- If **condition** is omitted, `true` will be used in its place.
- **statements** may contain zero or more statements.
- **init** is only evaluated once. It has the same effect as placing the
statement immediately above the `for` loop, except that a variable created in
**init** may only be referenced inside the **statements**.
- **next** is executed at the end of every iteration, even if that iteration
was interrupted with a `continue`. However, it is not executed in the case of a
`break`.

The **statements** may contain special statements (only available within a `for`
block):

- `continue` will cause the next iteration to begin immediately.
- `break` will cause the loop to stop immediately and proceed with the code
after the loop.

**condition** may be in one of three forms:

1. An expression that must be of type `bool`.
2. `<v> in <expression>` - A value iterator.
3. `<v>, <k> in <expression>` - A value and key iterator.

### Switch

1. `switch { <case>... }`
2. `switch { <case>... else { <statements> } }`
1. `switch <value> { <case>... }`
2. `switch <value> { <case>... else { <statements> } }`
3. **case** := `case <conditions> { <statements> }`

Where:

- A `switch` may contain zero or more **case** statements. Each **case**
(including **else**) may contain zero or more **statements**.
- A maximum of one **case** will be executed (including the **else**). However,
if none of the cases are `true` and there is no **else** then nothing will be
executed.
- **else** will always be executed if none of the previous **cases** were
`true`.
- **conditions** are evaluated in original order. If more than one match is
possible, only the first match will be executed.
- **conditions** must contain at least one condition (comma separated). If
**value** is not provided each **condition** must be a `bool`. Otherwise, each
**condition** must be the same type as the type of **value**.

Data Types
----------

ok supports these data types:

- `bool`: [Booleans](#booleans)
- `char`: [Characters](#characters)
- `data`: [Data](#data)
- `number`: [Numbers](#numbers)
- `string`: [Strings](#strings)

Expressions
-----------

An expression resolves to a single value and can be recursive. An expression is
one of:

1. A [literal](#Literals).
2. `(` [expression](#Expressions) `)`.
3. [expression](#Expressions) [binary operator](#Operators) [expression](#Expressions).
4. [unary operator](#Operators) [expression](#Expressions).

Functions
---------

1. `func <name>(<args>...) { <statements> }`
2. `func <name>(<args>...) <type> { <statements> }`
3. `func <name>(<args>...) (<types>...) { <statements> }`

Where:

- **name** must be a valid literal.
- **name** must be unique (case-sensitive) within the same package.
- **args** can have zero or more elements. Each element must have a name followed by a type. The argument names must be unique within this set of arguments.
- If a function returns multiple types, they must be comma-separated and be enclosed in parentheses (`()`).
- The **statements** may be empty.

Interpolation
-------------

TODO: This needs improvement.

Interpolation allows expressions of any type to be embedded in strings:

```
name = "Bob"
print("Hello, {name}. How are you?")
```

Interpolation can be used with any expression. The result doesn't even have to be a string.

```
print("3 + 5 = {3+5}")
```

The spaces added between {} are not required but might be easier to read.

```
total = 3.557
print("The total is ${ math.Round(total, 2) }")
```

Literals
--------

### Booleans

A boolean can be either `true` or `false`.

### Characters

A character represents a single symbol and is wrapped in single-quotes (`'`).
The symbol must be a UTF-8 code point.

Examples:

- `'a'` - valid ASCII and UTF-8.
- `'😃'` - valid UTF-8.
- `'hi'` - not valid.

### Data

A data value represents zero or more bytes. Data can be created with literals by
using backticks (`` ` ``).

Examples:

- ``` `` ``` - zero bytes.
- `` `hello` `` - 5 bytes.
- `` `😃` `` - 4 bytes.

### Numbers

Numbers can be represented in two forms. Each allows an optional proceeding negative sign:

- Integers: `1234`, `0`, `-230`, etc.
- Decimals: `1.23`, `17.0`, `0.0001`, etc.

Numbers are exact (unlike IEEE 754 floating-point approximations). Values and calculations do have a limitation of 20 significant figures. Provided you are not using extremely small or large values your calculations will be as precise as possible within these limitations.

- Zeros on the left will always be removed. For example `0012.3` will be reduced to `12.3`.
- Zeros on the right (after the decimal point) will also be removed. For example `0.1300` will be reduced to `0.13`.
- Numbers cannot start with a `.`. For example `.1` is not valid. However, `0.1` is valid.
- When printing numbers the precision is based on the value, following the first two rules described above. So `1.300` will display as `1.3`.
- There is no negative zero (`-0`). This is always normalized as `0`.
- Divide and remainder with a denominator of zero (ie. division by zero) will raise an error.

### Strings

Strings can be any length (including zero) and must be wrapped in double-quotes
(`"`).

Examples:

- `""` - an empty string (zero length).
- `"hello world"` - a string containing 11 characters.


Maps
----

Maps store an unordered collection of key-value pairs. The keys are strings and must be unique within the same map. The values can be of any type and there is no restriction on duplicate values.


Operators
---------

The following table describes the supported binary operators. All binary
operations require the same type on the left and right.

|       | `bool` | `char` | `data` | `number` | `string` |
| ----- | ------ | ------ | ------ | -------- | -------- |
| `+`   | No     | No     | Yes    | Yes      | Yes      |
| `+=`  | No     | No     | Yes    | Yes      | Yes      |
| `-`   | No     | No     | No     | Yes      | No       |
| `-=`  | No     | No     | No     | Yes      | No       |
| `*`   | No     | No     | No     | Yes      | No       |
| `*=`  | No     | No     | No     | Yes      | No       |
| `/`   | No     | No     | No     | Yes      | No       |
| `/=`  | No     | No     | No     | Yes      | No       |
| `%`   | No     | No     | No     | Yes      | No       |
| `%=`  | No     | No     | No     | Yes      | No       |
| `and` | Yes    | No     | No     | No       | No       |
| `or`  | Yes    | No     | No     | No       | No       |
| `==`  | Yes    | Yes    | Yes    | Yes      | Yes      |
| `!=`  | Yes    | Yes    | Yes    | Yes      | Yes      |
| `>`   | No     | Yes    | No     | Yes      | Yes      |
| `>=`  | No     | Yes    | No     | Yes      | Yes      |
| `<`   | No     | Yes    | No     | Yes      | Yes      |
| `<=`  | No     | Yes    | No     | Yes      | Yes      |

The following table describes the unary operators. Unary operators must appear
before the operand.

|       | `bool` | `char` | `data` | `number` | `string` |
| ----- | ------ | ------ | ------ | -------- | -------- |
| `++`  | No     | No     | No     | Yes      | No       |
| `--`  | No     | No     | No     | Yes      | No       |
| `-`   | No     | No     | No     | Yes      | No       |
| `not` | Yes    | No     | No     | No       | No       |

When evaluating expressions the order of operations is influenced by the
precedence of the operator. The precedence from most to least important:

1. `*`, `/`, `%`
2. `+`, `-`
3. `==`, `!=`, `>`, `>=`, `<`, `<=`
4. `and`
5. `or`
6. `+=`, `-=`, `*=`, `/=`, `%=`

Examples:

- `1 + 2 + 3` is evaluated as `(1 + 2) + 3`
- `1 + 2 * 3` is evaluated as `1 + (2 * 3)`
- `1 * 2 + 3` is evaluated as `(1 * 2) + 3`

Other notes:

1. All arithmetic operations return a number that has the same precision as the
greatest precision input.

2. The remainder operator (`%`) is not the same as a modulo operator. Whereas as
modulo operation will always return a positive number, a remainder may be
negative if one of the inputs is also negative.


Variables
---------

A variable holds a single value.

Variables must be defined (by assigning) before they can be referenced and may
be reassigned as long as the new value is of the same type.

A variable name is case-sensitive, must start with a letter and can contain
letters, digits and an underscore (`_`).