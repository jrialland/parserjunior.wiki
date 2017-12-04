The [CGrammar](https://github.com/jrialland/parserjunior/blob/master/grammar-c/src/main/java/net/jr/grammar/c/CGrammar.java) class implements the complete Ansi C grammar. More recent features like complex numbers, etc... from C11 are not taken into account, but it can parse quite complex code.

ANSI C is specific due to the fact that it cannot be parsed by a strict LALR(1) parser because it do not have a context-free grammar (notably for this [reason](https://en.wikipedia.org/wiki/The_lexer_hack), another explanation of it is given [here](http://calculist.blogspot.fr/2009/02/c-typedef-parsing-problem.html]) )  The CGrammar implementation deals with it by recording the name of the type definitions, and that using this list to tweak the type of the tokens that the lexer generate.

This particular way of solving the problem is called the "Lexer hack", and the CGrammar class implementation gives an example of how to deal with that, and parse grammars that are non strictly context-free.

