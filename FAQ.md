- [Why does "3 / 2 = 2?"](#why-does-3--2--2)
- [Why are there no constants (const)?](#why-are-there-no-constants-const)


## Why does "3 / 2 = 2?"

All numbers have a precision. The precision is the number of digits after the decimal place. For integers (whole numbers) the precision is zero. When performing any arithmetic operation the output precision will be the same as the highest input precision.

So, in this case, both inputs have a precision of 0 and so that is also used in the output precision. On top of that, any numbers are rounded half-up to fit within the precision, so `1.5` becomes `2`.

`3.0 / 2` or `3 / 2.0` would produce `1.5`.


## Why are there no constants (const)?

There is no particular reason why I decided to not include constants. It was more a matter of moving the language forward quickly and not knowing what impact it might have on the memory model further into ok's development.

If you think this is a missing feature, feel free to open an issue so it can be discussed.