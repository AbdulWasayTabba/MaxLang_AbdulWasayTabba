# MaxLang

A small compiler/interpreter for **MaxLang**, a toy expression language built around a `max(a, b)` built-in. Written in C++ as a compiler-construction project; it walks a program through every classic front-end phase and then runs it.

Single source file: [`MaxLang_AbdulWasayTabba/MaxLang.cpp`](MaxLang_AbdulWasayTabba/MaxLang.cpp) (~1,000 lines, standard library only).

## Pipeline

| Phase | Class | What it does |
|---|---|---|
| 1. Lexical analysis | `Lexer` | Turns source into tokens (`print`, `max`, identifiers, integer literals, `= ; ( ) , + - * /`), skips `//` comments, tracks line/column for errors |
| 2. Syntax analysis | `Parser` | Recursive-descent parser that builds an AST (`NumberNode`, `IdentifierNode`, `BinaryOpNode`, `MaxCallNode`, `AssignmentNode`, `PrintNode`), with `*` `/` binding tighter than `+` `-` |
| 3. Semantic analysis | `SemanticAnalyzer` + `SymbolTable` | Reports use of a variable before it is assigned |
| 4. Execution | `Interpreter` | Tree-walking evaluator over the AST; integer arithmetic, runtime error on division by zero |

Each phase prints its progress, the token list, the AST and the final symbol table, so the output doubles as a walkthrough of how the program was compiled.

## Grammar

```
Program        → Statement*
Statement      → Assignment | PrintStmt
Assignment     → IDENTIFIER '=' Expression ';'
PrintStmt      → 'print' Expression ';'
Expression     → Additive
Additive       → Multiplicative (('+' | '-') Multiplicative)*
Multiplicative → Primary (('*' | '/') Primary)*
Primary        → NUMBER | IDENTIFIER | MaxCall | '(' Expression ')'
MaxCall        → 'max' '(' Expression ',' Expression ')'
```

## Example

```
// comments are allowed
w = 5;
x = 10;
y = 15;
z = 20;
result = max(w + x, y * 2);   // 30
print result;
print max(result, z);         // 30
print max(max(1, 7), 3);      // 7
```

Using a variable before assigning it is caught in phase 3, before anything runs:

```
print max(x, y);
→ Semantic Error: Variable 'x' not declared
→ Semantic Error: Variable 'y' not declared
```

## Build and run

Visual Studio: open `MaxLang_AbdulWasayTabba.sln` and build (C++ console project).

Any C++14 compiler from the command line:

```bash
g++ -std=c++14 -O2 MaxLang_AbdulWasayTabba/MaxLang.cpp -o maxlang
```

Modes:

- `./maxlang program.max` — compile and run one source file.
- `./maxlang` with no arguments — runs the 10 built-in demo programs (`runTests()`: basic max, arithmetic, nesting, multiple statements, precedence, undefined-variable error, comments, literals, equal values, nested expressions), then opens an interactive prompt. Type code line by line, a blank line runs it, `exit` quits.

## Limitations

- Integers only (`int`); no floats, strings or booleans, so there is no real type checking.
- No unary minus — write `0 - 5` instead of `-5`.
- No control flow (`if`, loops) or user-defined functions; `max` is the only built-in.
- The demo programs in `runTests()` print their output for inspection; they are not assertions, so they do not fail automatically.

## Status

Complete as a course/learning project. The Visual Studio project is the build that was used; the `g++` command above is the expected equivalent for other platforms and was not re-verified on this README update.
