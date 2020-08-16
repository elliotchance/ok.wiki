* [asm](#asm)
* [build](#build)
* [doc](#doc)
* [run](#run)
* [test](#test)
* [version](#version)

asm
---

The `asm` tool is useful for debugging. It will print out human-readable
descriptions of each of the compiled instructions for one or more
functions. Usage:

```bash
ok asm package-name function1 function2 ...
```

Without providing any arguments it will use the current package and
output the `main` function, this is equivalent to running:

```bash
ok asm . main
```

Here is the output from the `hello-world` example:

```
func main():
    1 Assign                 # $1 = "Hello, World!"
    2 Print                  # print($1)
```

build
-----

The build tool will compile a package and produce a binary. The binary
is completely standalone and can be run on another computer.

```bash
$ ok build tests/hello-world
$ ./hello-world
Hello, World!
```

doc
---

The doc tool will generate Github-friendly Markdown for a package. To
see what this looks like you can have a look at the
[standard library](https://github.com/elliotchance/ok/tree/master/lib).

```bash
ok doc my/package
```

run
---

Programs in ok are directories containing one or more `.ok` files. You can run a
program by specifying the directory (or see the included `tests/`):

```bash
ok run my/program
```

test
----

Use `test` to run all tests in a package. Tests are placed in the same package
(directory) as the code they will test, but with a different file extension
(`.okt`):

```bash
ok test my/program
```

version
-------

`ok version` will show the current version and the date it was built.