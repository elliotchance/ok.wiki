# ok doc

Basic usage of the `ok doc` tool will generate and display docs in [Markdown format](https://www.markdownguide.org/basic-syntax/):

```bash
ok doc package
```

The `package` can be ommitted if you want to use the current directory.

## Generating a README

The easiest way to generate a README for your package is by running this in the root of your repository:

```bash
ok doc > README.md
```

You can see an [example of this](https://github.com/elliotchance/csv).

## General Documentation

To include general or package documentation, such a an overall description of the package, examples, etc. You should create a file in the same directory called `package.md`. The `ok doc` tool will inject the contents of this at the top of the output.