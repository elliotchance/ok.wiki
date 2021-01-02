So, what's the deal with OK?

**Type system** allows for [strongly typed](#strongly-typed) with a simplified set of types. All interfaces are implicit, so all functions are always repluggable.

**Testing** with [first-class testing](#first-class-testing) support.

**Portability** with ok as [a single binary](#everything-in-a-single-binary) and can also compile your program into a standalone binary.

**Safety** with no nil/null values, no impossible type casting and no shared/global memory.

Strongly Typed
--------------

OK is strongly typed. However, it has less types that most strongly typed languages because it doesn't directly expose underlying CPU types. These types are:

* [`bool`](https://github.com/elliotchance/ok/wiki/Language-Specification#booleans) is a `true` or `false` value.
* [`char`](https://github.com/elliotchance/ok/wiki/Language-Specification#characters) is a single character. Supports all UTF-8 up to 4 bytes.
* [`data`](https://github.com/elliotchance/ok/wiki/Language-Specification#data) is raw binary data.
* [`number`](https://github.com/elliotchance/ok/wiki/Language-Specification#numbers) is a decimal value with an exact value (this is not an approximation like floating-point types) so all arithmetic and math operation are exact. An internal maximum precision is used for non-exact calculations.
* [`string`](https://github.com/elliotchance/ok/wiki/Language-Specification#strings) is a UTF-8 string of any length (including zero).

These five fundamental types can be used in:

* [arrays](https://github.com/elliotchance/ok/wiki/Language-Specification#arrays) - an ordered sequence of values.
* [maps](https://github.com/elliotchance/ok#maps) - an unordered collection of key-value pairs


First-class Testing
-------------------

Testing is not just an added library of helpers, but rather it is built into the language itself.

Here is an example of some OK code we may want to test:

```
// main.ok

func add(a, b number) number {
    return a + b
}
```

Tests are placed in the same package (directory) as the source code, but with a different extension (`.okt`):

```
// main.okt

test "adding some numbers" {
    assert(add(3, 5) == 8)
    assert(add(3, 5) == 10)
}
```

The second assertion will fail. Here is how we run the tests with the output:

```
$ ok test tests/example-tests
tests/example-tests: adding some numbers: assert(8 == 10) failed
tests/example-tests: 1 failed 0 passed 2 asserts (60.638µs)
```

Everything in a Single Binary
-----------------------------

The binary for the release (you can [download it from the Releases page](https://github.com/elliotchance/ok/releases))
contains all of the tools and [standard library](https://github.com/elliotchance/ok/tree/master/lib) so there is zero installation or configuration. Just place the binary anywhere and start using it.