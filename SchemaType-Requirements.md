This page lists the software requirements needed to use the SchemaType framework and tools.
The requirements are intended to be as minimal and common as possible.

Many of the dependencies, like modules and tools are included in the [SchemaType code repository](https://github.com/schematype/schematype) or are fetched from the web on demand.

The dependencies below are the baseline needed to get set up.
They are all very common.

## Bash

The `stp` command is written in modern Bash and requires Bash 4.4 or higher to be installed on your system.
It does not require Bash 4.4+ you be your user shell; it just needs to be the `bash` program in your `PATH`.

If you cannot have Bash 4.4+ as the `bash` in your `PATH`, you can `export SCHEMATYPE_BASH=/path/to/bin/bash` to specify it explicitly.

### Bash for Mac OS X Users

The default Bash on Macs (`/bin/bash`) is version 3.2.
This will likely never change due to Bash's licensing requirements being in conflict with Apple's policies.

To install the required Bash 4.4+ all you need to do is run `brew install bash`.
This will add Bash 5.0+ to `/usr/local/bin`, which is generally in front of `/bin` in a `PATH` variable.
This is what SchemaType needs to work.

It will not change your shell from the default Bash 3.2 (`/bin/bash`).
You can do that yourself if you want to with the `chsh` command.

## Git

SchemaType makes use of the `git` command for various things.
Specifically, it makes use of `git worktree` which requires Git 2.7 (January 2016) or higher.

## GNU Make

The SchemaType code repository makes extensive use of GNU `make`.
We are requiring version 4.0 (October 2013) or higher for now.

## Perl (5)

Currently Perl is needed for a few small tasks.
Any version 5.10 (December 2007) or higher will work.
No additional modules are required,
This requirement will likely go away in the future.

## NodeJS

Currently the `schematype-compiler` (and other core parts) are written in JavaScript.
We require NodeJS version 6.0 (April 2016) or higher.
Any version of NodeJS can be installed in seconds with the `nvm` command-line tool.

The tooling will likely be rewritten or ported to another language(s) in the future.
JavaScript at least has the unique advantage that the tools can run natively in web browsers.

## `curl` or `wget`

You will need at least one of these common tools.
SchemaType tools use them to download SchemaType resources from the web.