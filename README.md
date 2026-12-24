# ft_printf

A custom implementation of the C standard library's `printf()` function, built as part of the 1337 / 42 Network curriculum.

## Overview

This project explores formatted output at a low level in C. It uses variadic arguments and dedicated conversion functions to print characters, strings, integers, hexadecimal values and memory addresses.

## Supported conversions

| Specifier | Output |
| --- | --- |
| `%c` | Character |
| `%s` | String |
| `%p` | Pointer address |
| `%d`, `%i` | Signed decimal integer |
| `%u` | Unsigned decimal integer |
| `%x`, `%X` | Lowercase or uppercase hexadecimal |
| `%%` | Literal percent sign |

## Build

Requirements: a C compiler, `make` and `ar`.

```bash
git clone https://github.com/abouabba/ft_printf_42.git
cd ft_printf_42
make
```

The Makefile builds the static library `libftprintf.a` using `-Wall -Wextra -Werror`.

## Example

Create a separate file named `example.c`:

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Hello, %s!\n", "world");
    ft_printf("Decimal: %d, hexadecimal: %x\n", 42, 255);
    return (0);
}
```

Compile and run it against the library:

```bash
cc -Wall -Wextra -Werror example.c libftprintf.a -o example
./example
```

## Project structure

- `ft_printf.c` — format parsing and argument dispatch.
- `ft_printf.h` — public declarations.
- `ft_putchar.c`, `ft_putstr.c` — character and string output.
- `ft_putnbr.c`, `ft_putunsigned.c` — decimal conversion.
- `ft_puthex.c`, `ft_puthexupper.c`, `ft_putpointer.c` — hexadecimal and pointer output.
- `Makefile` — compilation and library management.

## Makefile targets

| Command | Purpose |
| --- | --- |
| `make` | Build the static library |
| `make clean` | Remove object files |
| `make fclean` | Remove object files and the library |
| `make re` | Rebuild from scratch |

## Skills practiced

- Variadic functions and `<stdarg.h>`
- Format-string parsing and number conversion
- Modular C programming and static libraries
- Low-level output and compiler warnings

## Author

[Abdessamad Bouabbadi](https://github.com/abouabba) — 1337 / 42 Network.
