- [Is OK transpiled into Go?](#is-ok-transpiled-into-go)
- [Why are there no constants (const)?](#why-are-there-no-constants-const)


## Is OK transpiled into Go?

ok is not a transpiler. It compiles to an instruction set for the [ok VM](https://github.com/elliotchance/ok/tree/master/vm). This is just for simplicity early on (since writing a VM is much easier than an ASM compiler) as the language evolves quickly. If the language turns out to be useful I would like to remove the VM so it creates native binaries.

As a stepping stone (and for portability) [`ok build`](https://github.com/elliotchance/ok/wiki/Command:-build) creates a binary that includes the VM and compiled instructions so it can behave as a stand alone binary.


## Why are there no constants (const)?

There is no particular reason why I decided to not include constants. It was more a matter of moving the language forward quickly and not knowing what impact it might have on the memory model further into ok's development.

If you think this is a missing feature, feel free to open an issue so it can be discussed.