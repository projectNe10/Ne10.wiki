# Code layout

## Overview
The session is a short guide on code style, used in NE10. The whole library is written in C and NEON assembly, so the document concerns only the code written in C and assembly. 

## Code layout

Each single file must use a consistent formatting style. Currently used in NE10 and recommended formatting style looks as follows:

```c
if( a > 5 )
{
    int b = a*a;
    c = c > b ? c : b + 1;
}
else if( abs(a) < 5 )
{
    c--;
}
else
{
    printf( "a=%d is far to negative\n", a );
}
```

### The brief list of rules
   - Filenames are written in lower-case letters with upper-case prefix "NE10".
   - Headers have `.h` extension.
   - Implementation files have `.c`, `.neon.c`, `.neon.s`, `.asm.s`, extension
   - Every file includes apache license in the beginning
   - Do not use tabs. Indentation is four spaces. Lines should not be much longer than 100 characters.
   - Keep consistent formatting style in each particular source file (especially if you modify the existing code).
   - Only English should be used in comments and string literals.
   - External function names and data type names are written in mixed case. functions start with "ne10_". parameter are written in lowercase and "_".  External macros are written in upper case.
   - Use `EXTERN_C` macro within external functions.
   - Provide documentation for your code 