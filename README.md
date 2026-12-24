# Library of Babel

A Racket command-line experiment that generates random pages with configurable character sets and seeds.

> “The universe (which others call the Library) is composed of an indefinite and perhaps infinite number of hexagonal galleries, with vast air shafts between, surrounded by very low railings.”
>
> “The Library is a sphere whose exact center is any one of its hexagons and whose circumference is inaccessible.”
>
> — Jorge Luis Borges, “The Library of Babel”

The project references Borges’ story, which imagines a library containing every possible book made from a fixed set of characters.

## Features

- Generates a specified number of pages at a configurable page length.
- Supports alphabet, printable ASCII, broad Unicode, and safe Unicode character sets.
- Accepts a numeric seed for repeatable output.
- Prints a seed/book ID, page metadata, and generated text to the terminal.

## Run

The Racket source is verified runnable:

```sh
cd libB
racket babel.rkt -l 1250 -c 400 -s 1 -C alphabet
```

CLI options include `-l`/`--length`, `-c`/`--count`, `-s`/`--seed`, and `-C`/`--charset`.
