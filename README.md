ft_printf

A custom implementation of the standard C library function printf().

📖 About

ft_printf is a project from the 42 curriculum that consists of recreating the behavior of the standard C printf() function.

The goal is to understand variadic functions in C, string formatting, type conversions, and memory management while building a reusable output function from scratch.

This project provides a deeper understanding of how formatted output works internally.

🚀 Features
Custom implementation of printf().
Handling of variadic arguments using va_list.
Formatted output for different data types.
Character and string manipulation.
Decimal and unsigned integer conversion.
Hexadecimal number formatting.
Pointer address formatting.
Uppercase and lowercase hexadecimal output.
📂 Project Structure
text
ft_printf/
│
├── Makefile
├── ft_printf.c
├── ft_printf.h
├── ft_putchar.c
├── ft_puthex.c
├── ft_puthexupper.c
├── ft_putnbr.c
├── ft_putnbr_unsigned.c
├── ft_putpointer.c
└── ft_putstr.c

🔤 Supported Conversions
Conversion	Description
%c	Prints a single character
%s	Prints a string
%p	Prints a pointer address
%d	Prints a decimal integer
%i	Prints an integer
%u	Prints an unsigned integer
%x	Prints a hexadecimal number (lowercase)
%X	Prints a hexadecimal number (uppercase)
%%	Prints a percent sign
🛠️ Compilation

The project uses a Makefile to manage compilation.

Clone the repository:

bash
git clone <repository-url>


Navigate into the project directory:

bash
cd ft_printf


Compile the library:

bash
make


Check the Makefile for the available compilation and cleanup targets.

💻 Usage

Include the header file in your C program:

c
#include "ft_printf.h"


Example:

c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Hello, World!\n");
    ft_printf("Number: %d\n", 42);
    ft_printf("String: %s\n", "ft_printf");
    ft_printf("Hexadecimal: %x\n", 255);
    return (0);
}

🎯 Learning Objectives

Through this project, I developed my understanding of:

Variadic functions and argument handling in C.
The stdarg.h library (va_start, va_arg, va_end).
String manipulation and character output.
Number conversion between different bases.
Pointer representation and hexadecimal formatting.
Modular programming and code organization.
Memory management and efficient coding practices.
👨‍💻 Author

abouabba

42 Network Student

This project was developed as part of the 42 curriculum.
