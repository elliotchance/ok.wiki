ok has various value types including strings, numbers, booleans, etc. Here are a few basic examples.

```
func main() {
    // Strings, which can be added together with +.
    print("he" + "llo")

    // Numbers.
    print("1+1 =", 1+1)
    print("7.0/3.0 =", 7.0/3.0)

    // Booleans.
    print(true and false)
    print(true or false)
    print(not true)
}
```

```
$ ok run tests/example-values
hello
1+1 = 2
7.0/3.0 = 2.3333333333333333333
false
true
false
````