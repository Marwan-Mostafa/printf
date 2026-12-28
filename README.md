# _printf

A version of the C standard library's `printf`, written from scratch. It formats into a 1024-byte buffer and prints with the `write` system call.

Built as a pair project for the ALX Software Engineering programme.

## Example

```c
#include "main.h"

int main(void)
{
	_printf("[%5d] [%-5d] [%05d]\n", 42, 42, 42);
	_printf("%s is %#x in hex and %b in binary\n", "255", 255, 255);
	_printf("%r | %R\n", "Hello", "Hello");
	return (0);
}
```

Save it as `example.c` in the project folder, then build and run it with GCC on Linux:

```bash
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 *.c -o example
./example
```

```text
[   42] [42   ] [00042]
255 is 0xff in hex and 11111111 in binary
olleH | Uryyb
```

## What it supports

`int _printf(const char *format, ...);` returns the number of characters printed, or `-1` if the format is `NULL` or ends with a lone `%`.

| Specifier | Prints |
| --- | --- |
| `%c` `%s` `%%` | Character, string, percent sign |
| `%d` `%i` | Signed integer |
| `%u` `%o` `%x` `%X` | Unsigned integer in decimal, octal and hexadecimal |
| `%p` | Pointer address |
| `%b` | Unsigned integer in binary |
| `%S` | String, with non-printable characters shown as `\x` and their hex code |
| `%r` | String in reverse |
| `%R` | String in ROT13 |

The last four are not in the standard `printf`.

| Option | Values |
| --- | --- |
| Flags | `-` `+` `0` `#` and space |
| Width and precision | A number, or `*` to read it from the arguments |
| Length | `l` for long, `h` for short |

## How it works

1. `_printf` copies plain text into the buffer until it meets a `%`.
2. `get_flags`, `get_width`, `get_precision` and `get_size` read the options that follow.
3. `handle_print` looks the specifier up in a table and calls its function.
4. The `write_*` functions add the sign, prefix and padding, and print the result.

| File | Contents |
| --- | --- |
| `_printf.c` | Main loop and buffer |
| `get_flags.c` `_width.c` `get_precision.c` `get_size.c` | Option parsing |
| `handle_print.c` | Specifier table |
| `functions.c` `function1s.c` `function2s.c` | One function per specifier |
| `write_handlers.c` | Sign, prefix and padding |
| `_utils.c` | Small helpers |

## Testing

The output and return value were compared with glibc's `printf` on 44 calls covering the standard specifiers, flags, width, precision and length. All 44 matched.

## Known limits

- No floating-point specifiers, such as `%f`
- `%S` writes into the 1024-byte buffer without checking the length, so keep its strings short

## Authors

- [Marwan Mostafa](https://github.com/Marwan-Mostafa)
- Moaz ([mizoooooooo](https://github.com/mizoooooooo))
