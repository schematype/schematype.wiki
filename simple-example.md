Here is an example SchemaType schema file:

```
SchemaType 0.1.0

Import Core 0.1.2

# Type definitions:
contact := Map(
  + name => !words
  - phone => !phone[+!]
  - address => Map(
      + street => !phrase +40
      + city => !words
      + state => [@states]
      + zipcode => / {d}{5} /
    )
  - /favou?rite/ => Map(
      - number => !int (one-to-ten)
      - /colou?r/ => [red green blue]
      (@ > 0)
    )
)

words = Str / {word}{1,3,{s}} /    # 1-3 words separated by a space

phone = Map(
  + number => / ({d}+){1,5,{sep}} /
  + type => [mobile home work]
)

# Pattern variables:
word = / ({alpha}{1,20}) /
sep = / [{sp} {dash} {dot}] /

# List variables:
states = [
  AL AK AZ AR CA CO CT DE FL GA
  HI ID IL IN IA KS KY LA ME MD
  MA MI MN MS MO MT NE NV NH NJ
  NM NY NC ND OH OK OR PA RI SC
  SD TN TX UT VT VA WA WV WI WY
]

# Constraint variables:
one-to-ten = (1 <= . <= 10)
```

The first 2 lines are SchemaType directives.
The first line declares that the SchemaType spec version 0.1.0 is intended.
The second line imports all the SchemaType core types and variables for version 0.1.2.
'Core' is a special SchemaType keyword that expands to the a URL.
This is currently intended to be <https://github.com/schematype/schematype/tree/core/0.1.2>.
You could also use one of these to get the core SchemaType defined types:
```
SchemaType 0.0.1 +0.1.2
Import github:schematype/schematype/tree/core/0.1.2
Import https://github.com/schematype/schematype/tree/0.1.2/core/
Import https://types.schematype.org/0.1.2/core/
```

The types you import can be hosted by anyone, not just by SchemaType.
You can import any number of type repositories.
When you compile your schema, all the types referenced from other places are baked into the output.
Type repositories should always be versioned, and Imports should always declare a specific version.

This schema defines 3 named types: `contact`, `words`, and `phone`.
The `contact` type is "exported" because it is defined with the `:=` operator.
The `words` and `phone` types are not exported; only used internally.
Exported typedefs are the only ones that can be imported by other schemas.

A type containing key/value pairs is a mapping type.
A pair is defined `<marker> <key> => <type>`.
The markers are:
* `+` required pair
* `-` optional pair
* `&` additional pair
* `|` alternate pair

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
