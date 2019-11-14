Here is an example SchemaType schema file:

```
SchemaType v0.0.1

Import stp://core/#0.1.2

+contact =
  + name => !words
  ? phone => !phone[+!]
  ? address =>
    + street => !phrase +40
    + city => !words
    + state => !list/us-state-abbrev
    + zipcode => / {digit}{5} /
  ? favorite =>
    - number => [1..10]
    - color => [red green blue]

words = !str /{word}{1,3,{s}}/    # 1-3 words spearated by a space
```

The first 2 lines are SchemaType directives.
The first line declares that the SchemaType spec version v0.0.1 is intended.
The second line imports all the core types from the location that the `stp://` represents for SchemaType v0.0.1.
This is currently intended to be https://github.com/schematype/schematype/core/.
You could also use one of these to get the core SchemaType defined types:
```
SchemaType v0.0.1 +0.1.2
Import github:schematype/schematype/core/#0.1.2
Import https://github.com/schematype/schematype/tree/0.1.2/core/
Import https://types.schematype.org/0.1.2/core/
```

The types you import can be hosted by anyone, not just by SchemaType.
You can import any number of type repositories.
When you compile your schema, all the types referenced from other places are baked into the output.
Type repositories should always be versioned, and Imports should always declare a specific version.

This schema defines 2 named types: `contact` and `words`.
The `contact` type is "exported" because it starts with a `+`.
The `words` type is not exported; only used internally.
Exported typedefs are the only ones that can be imported by other schemas.

A type containing key/value pairs is a mapping type.
A pair is defined `<marker> <key> => <type>`.
The markers are:
* `+` required pair
* `?` optional pair
* `|` alternate pair
* `-` optional but one must be present

The mapping keys are of type "String" by default, but could be other types.

Tokens starting with `!` are type references.
They can be defined in the schema, but are often imported.
This schema file imports the SchemaType core types (of which there will be thousands).

It is common to have additional constraints after a typeref.
This actually creates a new anonymous type.
For example `!str +50 /{alnum}+ - ({digit}+)?/` starts with the `str` type imported from the core set, then adds a size constraint and a content constraint.
This becomes a new type internally.

Typerefs with a `[]` after the name are lists of that type.
Certain indicators can go inside the brackets:
* `!foo[+]` - one or more elements are required
* `!foo[!]` - elements must be unique

The following scalar constraints were used:
* `[x..y]` - a numeric range
* `[word word ...] - an enumeration
* +n - maximum length
