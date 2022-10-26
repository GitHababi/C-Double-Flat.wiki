# Syntax

Syntax in Cbb has a fairly straightforward syntax, similar to that of python. All statements in Cbb are finished with a semicolon (`;`), but this may be omitted in cases where the syntax is unambiguous. Blocks of code are surrounded by `{` and `}`. 

### Statement ambiguity
It is important to understand that the Cbb interpreter does not read newlines, so if the code is ambiguous if it was written in one line, then it would be possibly misinterpreted. For example, see the following code:
```
prompt: disp_prompt()
+math_rand(0,10)
```
The code would be seen as one line, so it will run not as two statements, but one, being a potential cause of bugs.
```
prompt : disp_prompt() + math_rand(0,10);
```

### Variable Declaration
Something you will want to do fairly often is declaring a variable. To do so, simply write the name, followed by a ':' (This is the 'assignment' operator), and then the expression you wish to set it to. For example, `foo: 10;`. 

### Expression Syntax
Cbb's expression syntax has built-in `+`, `-`, `/`, and `*` operators and parenthesis `(` `)` that follow the rules of PEMDAS. An expression can be a statement on its own, but it is not particularly useful unless you are calling a function. String literals are denoted with double quotes or single quotes. Escape sequences use `^`, valid escape sequences are:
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
### If/Else Syntax
If statements work according to the following syntax: `if <expression>: <statement>`. Else statements will run if not true, the syntax is as follows: `else: <statement>`. If an Else statement doesn't follow an If statement, it will run anyway as if there was no code block there at all.
### Function Syntax
Function declaration can be declared with an identifier, then args, which only care about order, not type or name, e.g., `my_function(x): return x * x'. This syntax can be generalized as `<function_name>(<arguments>):<statement>`.
### Dispose Syntax
The Dispose statement can be used to 'dispose' or 'delete' a variable once it is no longer necessary. Once a variable is disposed, if called, it will always respond with the default `0`. The syntax is fairly simple `dispose <variable>`
### AsName Syntax
In places where identifiers or variables are referenced, the `asname` expression can be used instead. For example, the function `square(x): return x * x` can be rewritten as `asname("square")(x): return x * x`. What is in the parenthesis of the asname expression is what is evaluated at runtime to produce a valid identifier, but if the identifier is NOT valid (i.e., reserved keywords or a string of digits) it will always return 0 or if being assigned to, it will simply not store it.

Hopefully, my English did not cause any brain rot in anyone potentially interested in this. Feel free to edit and expand upon what's written here if you understand or can explain the language better.

Continue onto the next section: [Custom Libraries](https://github.com/GitHababi/C-Double-Flat/wiki/Custom-Libraries/)
