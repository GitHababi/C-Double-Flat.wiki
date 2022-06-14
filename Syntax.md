# Syntax

Syntax in Cbb has a fairly straightforward syntax, similar to that of python. All statements in Cbb are finished with a semicolon (`;`), and blocks of code are surrounded by `{` and `}`. 

### Variable Declaration
Something you will want to do fairly often is declaring a variable. To do so, simply write the name, followed by a ':' (This is the 'assignment' operator), and then the expression you wish to set it to. For example, `foo: 10;`. 

### Expression Syntax
Cbb's expression syntax has built-in `+`, `-`, `/`, and `*` operators and parenthesis `(` `)` that follow the rules of PEMDAS. An expression can be a statement on its own, but it is not particularly useful unless you are calling a function. String literals are denoted with double quotes, not single quotes. Escape sequences use `^`, valid escape sequences are:
- `^t` for a tab
- `^n` for a newline
- `^"` for a double quote
- `^'` for a single quote
- `^^` for a ^

To call a function, you put the identifier and then surround a list of arguments with parenthesis. E.g. `disp_echo("Hello, World");`. 

### Boolean Expression Syntax
Cbb supports boolean expressions, with unary and binary expressions. Comparison operators have the highest precedence, valid operators are:
- `=` equals
- `!=` not equals
- `>` greater than
- `>=` greater than or equal to
- `<` less than
- `<=` less than or equal to
- `&` and
- `|` or
There is one unary operator `!` for 'not' that goes before the expression. E.g. `!(1 > 0)`.

### Loop Syntax
The 'Loop' statement will run its statement repeatedly until its condition is not true. The syntax is as follows: `loop <condition>: <statement>`.
### Repeat Syntax
The 'Repeat' statement will run its statement the number of times as specified by in its expression, it is computed exactly once at the beginning of the repetition. The syntax is as follows: `repeat <expression>: <statement>`.
## If/Else Syntax
## Function Declaration Syntax
## Dispose Syntax
## AsName Syntax