Basic Usage
-----------

The `asm` tool is useful for debugging. It will print out human-readable descriptions of each of the compiled instructions for one or more functions. Usage:

```bash
ok asm package-name function1 function2 ...
```

Without providing any arguments it will use the current package and output the `main` function, this is equivalent to running:

```bash
ok asm . main
```

Here is the output from the `hello-world` example:

```
func main():
    1 Assign                 # $1 = "Hello, World!"
    2 Print                  # print($1)
```

Glob Patterns
-------------

`asm` allows rudimentry glob matching of functions with "*" to match zero or more characters in the function name.

Examples:

- `*` - matches all functions.
- `Log*` - matches all functions begining with "Log".

**Note:** In bash `*` is a special character so you must wrap it in single or double quotes when using it in an argument. For example `ok asm "*"`