Branching with if and else in ok is straight-forward. In ok, there is no "if else". Instead you should use a switch if there are multiple cases.

```
func main() {

    // Here's a basic example.
    if 7%2 == 0 {
        print("7 is even")
    } else {
        print("7 is odd")
    }

    // You can have an if statement without an else.
    if 8%4 == 0 {
        print("8 is divisible by 4")
    }

    // Note that you don't need parentheses around conditions in ok, but that
    // the braces are required.
    num = 9
    if num < 10 {
        print(num, "has 1 digit")
    } else {
        print(num, "has multiple digits")
    }
}
```

```
$ ok run tests/example-if-else
7 is odd
8 is divisible by 4
9 has 1 digit
```