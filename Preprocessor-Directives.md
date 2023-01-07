(THIS ARTICLE IS INCOMPLETE)

# Preprocessor Directives
This page provides an overview on the usage and functionality of the available preprocessor directives in MCSharp. See [this](https://http.cat/404) page to learn how to read the syntax definitions.

Preprocessor directives are not actual code that the program executes. Instead, they are instructions for the preprocessor, the piece of the compiler that analyzes and cleans up the source code for further processing. Preprocessor directives allow you to modify the behaviour of the preprocessor, telling it if it should ignore certain pieces of code or replace one string of characters with another one. MCSharp supports the following preprocessor directives.

## #define
Syntax: `#define <name> (<value>)`  
`<name>` matches `[a-zA-Z_][a-zA-Z0-9_]+`  
`<value>` matches `.+$`

Usage: This preprocessor directive defines a token called `<name>` for the current compilation unit. Any occurence of the token in the code will result in that token being replaced by whatever was defined in `<value>`. The tokens defined by `#define` may also be used in conditional compilation with `#ifdef` and `#elif`. If `<name>` was already defined for the current compilation unit, the new define directive will overwrite the previous value. If `<value>` was omitted, the value will be assumed to be `1`.

## #undef
Syntax: `#undef <name>`  
`<name>` matches `[a-zA-Z_][a-zA-Z0-9_]+`

Usage: `#undef` undefines a token for the current compilation unit. The preprocessor will from then on stop replacing any occurences of `<name>` with the value. If undef is used on an unknown token, the preprocessor will ignore it but throw out a warning.

## #ifdef
Syntax: `#ifdef <name>|<bool expr>`  
`<name>` matches `[a-zA-Z_][a-zA-Z0-9_]+`  
`<bool expr>` is a boolean expression

Usage: Starts a conditional compilation block. If only a token name was given, the preprocessor will include the next lines of code in the compilation until the next `#elif` or `#endif` directive if and only if a token with called `<name>` is defined for the current compilation unit. If `<bool expr>` was given instead, it will pass the next lines of code until the next `#elif` or `#endif` to the compiler if the expression evaluates to true. If the predefined token `__VERSION__` was used in the boolean expression, the value it is getting compared against has to match `\d+\.\d+(\.\d+)?`, and their relationship behaves different from the traditional way to comparing two values.

## #elif
Syntax: `#elif <name>|<bool expr>`  
`<name>` matches `[a-zA-Z_]+\w+`
`<bool expr>` is a boolean expression

Usage: Can only be used between a `#ifdef` and `#endif` directive. Will be ignored by the preprocessor otherwise and a warning will be logged. Other than that, it behaves the same way as the `#ifdef` directive.

## #endif
Syntax: `#endif`

Usage: Ends a conditional compilation block. If used outside of a conditional compilation block, it will be ignored and a warning will be logged.