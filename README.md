# MaxLang By AbdulWasayTabba
# MaxLang Compiler

A custom compiler implementation for **MaxLang** - a simple programming language designed to find maximum values. This project demonstrates the complete compiler pipeline from lexical analysis to execution.

## 🚀 Features

- **Lexical Analysis** - Tokenizes source code into meaningful symbols
- **Syntax Analysis** - Builds an Abstract Syntax Tree (AST)
- **Semantic Analysis** - Type checking and variable validation
- **Interpretation** - Direct execution of compiled code
- **Error Handling** - Detailed error messages with line and column numbers
- **Symbol Table** - Variable management and tracking
- **Comment Support** - Single-line comments with `//`

## 📋 Language Syntax

MaxLang supports the following features:

### Keywords
- `print` - Output values to console
- `max` - Find maximum of two values

### Operators
- Arithmetic: `+`, `-`, `*`, `/`
- Assignment: `=`

### Example Programs

```javascript
// Basic max function
x = 5;
y = 3;
print max(x, y);

// Arithmetic expressions
a = 10;
b = 20;
print max(a + 5, b - 3);

// Nested max calls
x = 5;
y = 10;
z = 7;
print max(max(x, y), z);

// Complex expressions
result = max(2 * 3 + 4, 10 - 2 * 2);
print result;
```

## 🛠️ Building the Project

### Prerequisites
- C++11 or higher
- GCC, Clang, or MSVC compiler

### Compilation

**Using g++:**
```bash
g++ -std=c++11 maxlang_compiler.cpp -o maxlang
```

**Using Visual Studio:**
1. Open the project in Visual Studio
2. Build → Build Solution (F7)

**Using CMake:**
```bash
mkdir build
cd build
cmake ..
make
```

## 💻 Usage

### Run Test Suite
```bash
./maxlang
```
This will run all built-in tests demonstrating various language features.

### Compile a File
```bash
./maxlang program.max
```

### Interactive Mode
```bash
./maxlang
```
Then enter code line by line. Press Enter twice to execute.

## 📊 Compiler Phases

The compiler processes code through four distinct phases:

1. **Lexical Analysis (Lexer)**
   - Converts source code into tokens
   - Handles comments and whitespace
   - Reports lexical errors

2. **Syntax Analysis (Parser)**
   - Builds Abstract Syntax Tree (AST)
   - Validates grammar rules
   - Implements operator precedence

3. **Semantic Analysis**
   - Variable declaration checking
   - Type validation
   - Initialization tracking

4. **Execution (Interpreter)**
   - Evaluates expressions
   - Manages symbol table
   - Executes statements

## 🎯 Language Grammar

```
Program     → Statement*
Statement   → Assignment | PrintStmt
Assignment  → IDENTIFIER '=' Expression ';'
PrintStmt   → 'print' Expression ';'
Expression  → Additive
Additive    → Multiplicative (('+' | '-') Multiplicative)*
Multiplicative → Primary (('*' | '/') Primary)*
Primary     → NUMBER | IDENTIFIER | MaxCall | '(' Expression ')'
MaxCall     → 'max' '(' Expression ',' Expression ')'
```

## 📁 Project Structure

```
maxlang-compiler/
├── maxlang_compiler.cpp    # Main compiler source
├── README.md               # This file
└── examples/               # Example programs
    ├── basic.max
    ├── nested.max
    └── arithmetic.max
```

## 🧪 Test Suite

The compiler includes 10 comprehensive tests:

1. Basic max function
2. Max with arithmetic
3. Nested max calls
4. Multiple statements
5. Complex expressions
6. Undefined variable error (error handling)
7. Comments support
8. Direct numbers
9. Equal values
10. Complex nested expressions

## 🔍 Example Output

```
============================================================
           MaxLang Compiler - v1.0                          
           Maximum Finder Language Compiler                 
============================================================

=== SOURCE CODE ===
x = 5;
y = 3;
print max(x, y);

[Phase 1] Starting Lexical Analysis...
>> Lexical Analysis Complete - 11 tokens generated

[Phase 2] Starting Syntax Analysis (Parsing)...
>> Syntax Analysis Complete - AST generated

[Phase 3] Starting Semantic Analysis...
>> No semantic errors found

[Phase 4] Starting Program Execution...
Output:
5

>> Compilation and Execution Successful!
```

## 🐛 Error Handling

The compiler provides detailed error messages:

```javascript
print max(x, y);
```

**Output:**
```
=== SEMANTIC ERRORS ===
Semantic Error: Variable 'x' not declared
Semantic Error: Variable 'y' not declared
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Your Name**
- GitHub: [AbdulWasayTabba](https://github.com/AbdulWasayTabba)

## 🙏 Acknowledgments

- Inspired by classic compiler design principles
- Built as a learning project for compiler construction
- Thanks to the compiler design community



## 🔗 Resources

- [Compiler Design Principles](https://en.wikipedia.org/wiki/Compiler)
- [Abstract Syntax Trees](https://en.wikipedia.org/wiki/Abstract_syntax_tree)
- [Lexical Analysis](https://en.wikipedia.org/wiki/Lexical_analysis)

---

⭐ Star this repository if you found it helpful!
