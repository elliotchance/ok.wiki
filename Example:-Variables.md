In ok, variables are explicitly declared and used by the compiler to e.g. check type-correctness of function calls.

Every variable has a type, but that type is inferred from the expression or value being assigned to it.

```
func main() {

    // Declare a variable.
    a = "initial"
    print(a)

    // ok will infer the type of initialized variables.
    b = true
    print(b)

    c = 1.23
    print(c)
}
```

```
$ ok run tests/example-variables
initial
true
1.23
```