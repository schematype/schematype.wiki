This is a set of topics that should each be moved into their own page.
They are in no particular order.

----
Parts of the SchemaType project:

* SchemaType specification
* SchemaType compiler
* SchemaType test suites
  * Compiler
  * Validators
  * Code generators
* Core type definitions
* The `stp` CLI
  * compile, validate, generate, lint
  * Plugin based

----
Formats that could possibly de defined by SchemaType:

* ASN.1
* BSON
* CSV
* JSON
* Protobuf
* Spreadsheets
* SQL DBs
* TSV
* YAML

----
Regular expressions are a part of the SchemaType language for defining string constraints.
We expand the PCRE regex language in a few ways:

* The regex DSL uses the common `/ … /` format
* Whitespace is ignored in regex definitions allowing for a more readable format
  * `//` is used to cancel this feature
* SchemaType adds regex variables:
  * `/ {digit}{3,5} /` expands to `/^[0-9]{3,5}$/`
  * These can be defined inline: `foo := "[0-9]"
  * Or imported from other typedefs
* The syntax `{n,m,s}` means from `n-m` occurences separated by `s`
  * `s` can be any regex pattern
* Regexes are anchored by default: `/…/` == `/^…$/`
* `.` includes newlines by default (`s` flag)
* `^` and `$` match on any line (`m` flag)
* No flags are supported except PCRE inline flags

----
The stp DSL can be indentation scoped or use `{}` and `;`:

```
+something =
  + foo => [1..9]
  ? bar => !other

other = / [xy]+ /
```

can be written:

```
+something = {
  + foo => [1..9];
  ? bar => / [xy]+ /;
}

other = / [xy]+ /;
```

or even as one line:

```
+something = { + foo => [1..9]; ? bar => / [xy]+ /; }; other = / [xy]+ /
```

----
The `SchemaType v#.#.#` line is required and must be first content line of an stp file.
It can be omitted for one line typedefs.

This:
```
SchemaType v0.0.1 +0.1.2
```

Is the same as:
```
SchemaType v0.0.1

Import stp://core/#0.1.2
```

----
File extensions:

* `stp` - SchemaType DSL type definition file
* `stpx` - Compiled to the standard formate (JSON encoded)
  * Used by the compiler to Import external sources
  * The stpx format is deifned by an stp typedef
* `stpb` - Compiled to a binary format
* `stpx.<fmt>` - Compiled to code
  * `stpx.c` Compiled to C code
