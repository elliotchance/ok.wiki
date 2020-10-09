# Writing Tests

Tests are placed in files with a `.okt` extension. It is recommended that you put tests in the same package that you are testing.

Within a test file, you can use `test` syntax contains `assert` statements:

```ok
test "adding two numbers" {
  assert(Add(5, 3) == 8)
}
```

# Running Tests

Run all tests for the current diretory:

```bash
ok test
```

Or, specify a package to run:

```bash
ok test my/package
```

# Assertions

The `assert` statement is how tests verify results and behavior, it supports two syntax:

- `assert(<binary expression>)` - Any binary expression.
- `assert(<call> raise <type or value>)` - Used to test if a call will raise an error. See *Asserting Errors*.

## Asserting Errors

Errors can be verified by providing a type or value. A type will success if the error raised matches that type, for example

```ok
// Verify that calling something() will raise an Error.
assert(something() raise Error)
```

Whereas a value can be used to verify an error more specifically:

```ok
// Verify that calling something() will raise an Error and it's message is "some message"
assert(something() raise Error("some message"))
```