*This project has been created as part of the 42 curriculum by vcoelho*

# Description

Libft is a project from the 42 School curriculum. The goal of this project is to create a personal C library by reimplementing several standard C library functions, as well as developing additional utility functions.

Instead of relying on existing library functions, the objective is to understand how they work internally and recreate their behaviour from scratch.

The result is a static library called libft.a, which can be reused in future C projects. This project helps develop a deeper understanding of C programming, memory management, pointers, strings, data manipulation, and linked lists.

## Instructions
### Compilation

To compile the library, clone the repository and navigate to the project directory:

git clone git clone https://github.com/saybear200/42.git
cd libft


Run the following command to compile the library:

make


This generates the static library libft.a.

Makefile Commands

The project includes the following Makefile rules:

make: Compiles all source files and creates libft.a.
make clean: Removes all object files (.o).
make fclean: Removes object files and the compiled library (libft.a).
make re: Removes existing compiled files and recompiles the entire library.
Using the Library

To use Libft in another C project, include the header file:

c
#include "libft.h"


Compile your program by linking the library:

bash
cc main.c -L. -lft -I. -o program


You can then execute your program:

bash
./program
This project has been created as part of the 42 curriculum by vcoelho

Description

Libft is a project from the 42 School curriculum. The goal of this project is to create a personal C library by reimplementing several standard C library functions, as well as developing additional utility functions.

Instead of relying on existing library functions, the objective is to understand how they work internally and recreate their behaviour from scratch.

The result is a static library called libft.a, which can be reused in future C projects. This project helps develop a deeper understanding of C programming, memory management, pointers, strings, data manipulation, and linked lists.

Instructions
Compilation

To compile the library, clone the repository and navigate to the project directory:

git clone git clone https://github.com/saybear200/42.git
cd libft


Run the following command to compile the library:

make


This generates the static library libft.a.

Makefile Commands

The project includes the following Makefile rules:

make: Compiles all source files and creates libft.a.
make clean: Removes all object files (.o).
make fclean: Removes object files and the compiled library (libft.a).
make re: Removes existing compiled files and recompiles the entire library.
Using the Library

To use Libft in another C project, include the header file:

c
#include "libft.h"


Compile your program by linking the library:

bash
cc main.c -L. -lft -I. -o program


You can then execute your program:

bash
./program

Library Description

Libft is a custom C library containing reimplementations of standard C library functions and additional utility functions.

All functions are written from scratch and follow the 42 School coding standards (Norminette). The library is organized into different categories to make its functionality easier to understand and maintain.

1. Character Checking and Conversion

These functions allow checking and converting individual characters.

Function	Description
ft_isalpha	Checks whether a character is an alphabetic letter.
ft_isdigit	Checks whether a character is a digit (0-9).
ft_isalnum	Checks whether a character is alphanumeric.
ft_isascii	Checks whether a character belongs to the ASCII character set.
ft_isprint	Checks whether a character is printable.
ft_toupper	Converts a lowercase letter to uppercase.
ft_tolower	Converts an uppercase letter to lowercase.
2. String Manipulation

These functions provide operations for handling and manipulating strings.

Function	Description
ft_strlen	Calculates the length of a string.
ft_strchr	Searches for the first occurrence of a character in a string.

1. **Library Description**

Libft is a custom C library containing reimplementations of standard C library functions and additional utility functions.

All functions are written from scratch and follow the 42 School coding standards (Norminette). The library is organized into different categories to make its functionality easier to understand and maintain.

2. **Character Checking and Conversion**

These functions allow checking and converting individual characters.

Function	Description
ft_isalpha	Checks whether a character is an alphabetic letter.
ft_isdigit	Checks whether a character is a digit (0-9).
ft_isalnum	Checks whether a character is alphanumeric.
ft_isascii	Checks whether a character belongs to the ASCII character set.
ft_isprint	Checks whether a character is printable.
ft_toupper	Converts a lowercase letter to uppercase.
ft_tolower	Converts an uppercase letter to lowercase.

3. **String Manipulation**

These functions provide operations for handling and manipulating strings.

Function	Description
ft_strlen	Calculates the length of a string.
ft_strchr	Searches for the first occurrence of a character in a string.
ft_strrchr	Searches for the last occurrence of a character in a string.
ft_strncmp	Compares two strings up to a specified number of characters.
ft_strlcpy	Copies a string into a destination buffer with size limitation.
ft_strlcat	Concatenates strings while respecting the destination buffer size.
ft_strnstr	Searches for a substring within a string, up to a specified length.
ft_strdup	Creates a dynamically allocated duplicate of a string.
ft_substr	Extracts a substring from a string.
ft_strjoin	Concatenates two strings into a newly allocated string.
ft_strtrim	Removes specified characters from the beginning and end of a string.
ft_split	Splits a string into an array of strings using a delimiter.
ft_strmapi	Applies a function to each character of a string to create a new string.
ft_striteri	Applies a function to each character of a string using its index.

4. **Memory Manipulation**

These functions handle memory allocation, initialization, copying, and comparison.

Function	Description
ft_memset	Fills a memory area with a specified byte.
ft_bzero	Sets a memory area to zero.
ft_memcpy	Copies a block of memory to another location.
ft_memmove	Copies memory safely, including overlapping memory areas.
ft_memchr	Searches for a byte within a memory area.
ft_memcmp	Compares two memory areas.
ft_calloc	Allocates memory and initializes it to zero.
5. **Conversion**

Functions that convert data between different representations.

Function	Description
ft_atoi	Converts a string into an integer.
6. **File Descriptor Output**

These functions allow writing characters, strings, and numbers to a specified file descriptor.

Function	Description
ft_putchar_fd	Writes a character to a file descriptor.
ft_putstr_fd	Writes a string to a file descriptor.
ft_putendl_fd	Writes a string followed by a newline to a file descriptor.
ft_putnbr_fd	Writes an integer to a file descriptor.
7. **Linked List Manipulation (Bonus)**

The bonus part of Libft introduces singly linked lists through the t_list structure.

c
typedef struct s_list
typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;


Each node contains a pointer to its content and a pointer to the next node in the list.

The following functions allow the creation, manipulation, and deletion of linked lists:

Function	Description
ft_lstnew	Creates a new list node.
ft_lstadd_front	Adds a node to the beginning of a list.
ft_lstsize	Counts the number of nodes in a list.
ft_lstlast	Returns the last node of a list.
ft_lstadd_back	Adds a node to the end of a list.
ft_lstdelone	Deletes a single node and frees its content using a given function.
ft_lstclear	Deletes and frees an entire list.
ft_lstiter	Applies a function to the content of every node.
ft_lstmap	Creates a new list by applying a function to each node's content.
Technical Choices
Language: C
Compiler: CC
Build system: Makefile
Library format: Static library (.a)
Header file: libft.h
Coding standard: 42 Norm

The library is designed to be modular and reusable. Each function has a specific responsibility, making the code easier to maintain, test, and integrate into other projects.

# Resources

The following resources were useful during the development of this project:

C Reference - cppreference: Documentation for standard C functions and language features.
Linux Manual Pages: Information about standard library functions and system calls.
GNU Compiler Collection (GCC): Compiler documentation.
GNU Make Manual: Documentation about Makefiles and compilation.
42 School: Information about the 42 curriculum and its programming methodology.
AI Usage

Artificial Intelligence tools, specifically ChatGPT, were used as supplementary resources during the development of this project.

## AI assistance was used for:

Clarifying the behaviour and purpose of certain standard C library functions.
Understanding concepts such as pointers, memory allocation, linked lists, and string manipulation.
Explaining potential edge cases and helping identify possible implementation issues.
Assisting with the organization and structure of the README documentation.
Improving the clarity of technical explanations.

AI was used as a learning and documentation support tool, rather than as a replacement for understanding the code. The implementation, testing, debugging, and final verification of the functions were carried out by the project author.
