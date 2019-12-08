This page describes how to install the software for the SchemaType project.

## Prerequisites

The following things are needed on your system in order to use the SchemaType framework.

* Bash 4.4+
* Git 2.7+
* GNU Make 4+
* Perl 5.10+
* NodeJS 6.0+
* `curl` or `wget`

See the [[SchemaType Requirement]] page for full details.

## Installation

All you need to do to get started is get the [SchemaType code repository](https://github.com/schematype/schematype) and `source` a startup file:

```
# Clone the SchemaType repo to some place on your system:
git clone https://github.com/schematype/schematype /path/to/schematype
# Source the startup file (Bash or Zsh):
source /path/to/schematype/.rc
# Or for the Fish shell:
source /path/to/schematype/.rc.fish
```

To make the SchemaType activation permanent, add the appropriate `source ...` line to your shell's startup file (`~/.bashrc`, `~/.zshrc`, etc).

It is the intention that SchemaType will be able to work under all user shells. Support for more shells will be added soon.
