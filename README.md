# ⚙️ K0 Compiler — Kotlin Subset Compiler

A compiler implementation for **K0**, a statically typed subset of the Kotlin programming language.

Built in C using **Flex** and **Bison**, this project implements the major stages of a compiler frontend and intermediate-code generator, including lexical analysis, parsing, automatic semicolon insertion, symbol-table construction, semantic analysis, type checking, and three-address code generation.

The project was developed incrementally as part of **CSE 423 — Compilers**.

---

## 🚀 Overview

The K0 compiler accepts Kotlin-style `.kt` source files and processes them through a traditional compiler pipeline:

```text
Kotlin Source (.kt)
        │
        ▼
┌───────────────────┐
│ Lexical Analysis  │
│      Flex         │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ Automatic         │
│ Semicolon         │
│ Insertion (ASI)   │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ Syntax Analysis   │
│      Bison        │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ Parse Tree / AST  │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ Symbol Tables     │
│ + Name Resolution │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ Type & Semantic   │
│ Checking          │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ Three-Address     │
│ Code Generation   │
└─────────┬─────────┘
          │
          ▼
 Intermediate Code
       (.ic)
```

The final compiler implementation is located in **`hw6/`**.

---

## ✨ Features

The compiler implements several major components normally found in a compiler frontend.

### Lexical Analysis

The lexer is implemented with **Flex** and recognizes Kotlin/K0 tokens including:

* Identifiers
* Keywords
* Integer literals
* Floating-point literals
* String literals
* Character literals
* Boolean literals
* Null literals
* Arithmetic operators
* Logical operators
* Comparison operators
* Assignment operators
* Delimiters and punctuation
* Comments

Token metadata tracks information such as source text, filename, line number, and literal values.

---

### Parsing

Syntax analysis is implemented using **Bison** with an LALR grammar.

The parser builds a tree representation of the source program that is passed into later compiler stages.

Supported syntax includes constructs such as:

```kotlin
val x: Int = 10
var y = 20

fun add(x: Int, y: Int): Int {
    return x + y
}

if (x > 0) {
    println(x)
}

while (x < 10) {
    x++
}
```

The grammar also supports a larger collection of Kotlin-style expressions, declarations, function definitions, operators, control-flow structures, and type annotations.

---

## ↩️ Automatic Semicolon Insertion

Kotlin does not require explicit semicolons at the end of most statements.

To support this behavior, the compiler contains a custom **Automatic Semicolon Insertion (ASI)** layer between the lexer and parser.

```text
Flex Lexer
    │
    ▼
Raw Tokens
    │
    ▼
ASI
    │
    ├── examines newlines
    ├── determines statement boundaries
    └── inserts semicolons when appropriate
    │
    ▼
Bison Parser
```

This allows K0 programs to maintain Kotlin-style newline-sensitive syntax without requiring explicit semicolons.

---

## 🌳 Parse Tree

During parsing, the compiler constructs a tree representation of the program.

The tree stores information used by later passes, including:

* Grammar production
* Child nodes
* Token information
* Source locations
* Type information
* Intermediate-code addresses

The tree can be printed using the:

```bash
-tree
```

option.

For example:

```bash
./k0 -tree test_cases/hello.kt
```

---

## 📚 Symbol Tables

After parsing, the compiler performs symbol-table construction and name resolution.

Symbol tables track declarations such as:

* Variables
* Constants
* Function parameters
* Functions
* Types
* Scope information

The implementation supports nested scopes and chained symbol lookup.

The symbol-table pass is split into two major stages:

```text
buildsyms()
    │
    └── discovers declarations and builds scopes

checksyms()
    │
    └── resolves identifier usage and validates symbols
```

Symbol tables can be displayed with:

```bash
./k0 -symtab test_cases/valid.kt
```

---

## 🔎 Semantic Analysis

The semantic-analysis passes detect errors that cannot be identified from grammar rules alone.

Examples include:

### Undeclared Identifiers

```kotlin
x = 10
```

when `x` has never been declared.

### Redeclarations

```kotlin
val x = 10
val x = 20
```

### Invalid Assignments

```kotlin
val x = 10
x = 20
```

Assignments to immutable values can be rejected.

### Invalid Types

```kotlin
var x: Int = "hello"
```

### Invalid Operators

```kotlin
true + false
```

The compiler reports semantic errors with source-file and line information where available.

---

## 🧠 Type System

The project includes its own internal representation of K0 types.

Supported type concepts include primitive types such as:

```text
Int
Float
Double
Boolean
String
Char
Long
Byte
Short
```

as well as constructs including:

```kotlin
Int?
String?
Array<Int>
Array<String>
```

The type checker performs operations such as:

* Assignment compatibility
* Expression type inference
* Arithmetic operand checking
* Logical operand checking
* Comparison checking
* Mutability checking
* Nullability checking
* Function-body type analysis

For example:

```kotlin
var x: Int = 10
```

is valid, while:

```kotlin
var x: Int = "hello"
```

produces a semantic type error.

The implementation also includes limited numeric widening behavior such as:

```text
Int → Float
```

where supported by the type checker.

---

## 🧩 Three-Address Code Generation

Programs that successfully pass semantic analysis are translated into **three-address intermediate code (TAC)**.

The code generator traverses the parsed program and creates intermediate instructions for expressions and statements.

Conceptually, an expression such as:

```kotlin
x = a + b * c
```

can be represented as:

```text
t1 = b * c
t2 = a + t1
x  = t2
```

This intermediate representation separates the frontend of the compiler from a potential future machine-code backend.

Generated intermediate code is written to:

```text
.ic
```

files.

---

## 🧵 String Constants

The code generator also maintains a string-constant region.

String literals are collected during code generation, assigned offsets, and emitted into the intermediate representation.

The implementation handles escaped characters and aligns string storage within the generated string region.

---

## 📁 Repository Structure

The repository contains the compiler's development across multiple labs and homework assignments.

```text
CSE423-Compilers/
│
├── hw1/
│   └── Early Kotlin and compiler exercises
│
├── hw2/
│   └── Lexer development
│
├── hw3/
│   └── Parser and parse-tree development
│
├── hw4/
│   └── Grammar and symbol-table work
│
├── hw5/
│   └── Type system and semantic analysis
│
├── hw6/
│   └── Final compiler implementation
│
├── hw7/
│
├── lab1/
├── lab2/
├── lab3/
├── Lab4/
├── lab5/
├── lab6/
├── lab7/
├── lab8/
├── lab9/
├── lab10/
├── lab11/
├── lab12/
│   └── Incremental compiler exercises
│
├── Slides/
│   └── Course/reference material
│
└── README.md
```

The most complete compiler implementation is contained in:

```text
hw6/
```

---

## 📂 Final Compiler Structure

```text
hw6/
│
├── k0gram.y
│   └── Bison grammar and compiler entry point
│
├── k0lex.l
│   └── Flex lexical analyzer
│
├── asi.c
│   └── Automatic Semicolon Insertion
│
├── tree.c
├── tree.h
│   └── Parse-tree representation and utilities
│
├── symtab.c
├── symtab.h
│   └── Symbol-table implementation
│
├── symscan.c
├── symscan.h
│   └── Symbol discovery and resolution
│
├── type.c
├── type.h
│   └── Internal K0 type representation
│
├── typecheck.c
├── typecheck.h
│   └── Semantic and type checking
│
├── tac.c
├── tac.h
│   └── Three-address-code representation
│
├── codegen.c
├── codegen.h
│   └── Intermediate-code generation
│
├── token.h
│   └── Token representation
│
├── prodrule.h
│   └── Grammar production constants
│
├── Makefile
│
└── test_cases/
    ├── Test_full_v2.kt
    ├── hello.kt
    ├── valid.kt
    ├── errors.kt
    ├── err_arith.kt
    ├── err_immut.kt
    ├── err_logical.kt
    ├── err_not.kt
    ├── err_null.kt
    ├── err_redecl.kt
    └── err_type_decl.kt
```

---

## 🛠️ Technologies

The compiler is implemented primarily with:

| Technology        | Purpose                      |
| ----------------- | ---------------------------- |
| **C**             | Core compiler implementation |
| **Flex**          | Lexical analysis             |
| **Bison**         | LALR parsing                 |
| **GCC**           | C compilation                |
| **Make**          | Build automation             |
| **Kotlin syntax** | Input language               |

---

## 📦 Requirements

A Unix/Linux-style development environment is recommended.

You will need:

```text
gcc
make
flex
bison
```

On Ubuntu/Debian:

```bash
sudo apt update
sudo apt install gcc make flex bison
```

On macOS with Homebrew:

```bash
brew install flex bison
```

Depending on your macOS configuration, Homebrew's versions of Flex/Bison may need to be added to your PATH.

---

## 🔨 Building the Compiler

Navigate to the final compiler directory:

```bash
cd hw6
```

Build with:

```bash
make
```

The build process generates the Bison and Flex source files and compiles the project into:

```text
k0
```

To remove generated files and rebuild:

```bash
make clean
make
```

---

## ▶️ Usage

The compiler accepts one or more `.kt` source files.

Basic usage:

```bash
./k0 <file.kt>
```

For example:

```bash
./k0 test_cases/hello.kt
```

A valid program completes semantic analysis and generates an intermediate-code file.

The general command syntax is:

```bash
./k0 [-tree] [-symtab] <file.kt>
```

---

## 🌳 Print the Parse Tree

Use:

```bash
./k0 -tree test_cases/hello.kt
```

to print the generated parse tree.

---

## 📖 Print Symbol Tables

Use:

```bash
./k0 -symtab test_cases/valid.kt
```

to display symbol-table information after successful semantic analysis.

---

## 📄 Intermediate-Code Output

When compilation succeeds, the compiler calls the code-generation pass and creates an `.ic` output file corresponding to the input program.

For example:

```bash
./k0 test_cases/hello.kt
```

produces intermediate code for the successfully compiled program.

The generated representation contains instructions used by the compiler's TAC system as well as information such as string constants and temporary storage.

---

## 🧪 Testing

Several test programs are included under:

```text
hw6/test_cases/
```

### Valid Programs

```text
hello.kt
valid.kt
Test_full_v2.kt
```

These exercise supported K0 language features and successful compilation paths.

### Error Tests

The repository also contains targeted semantic-error tests:

```text
err_arith.kt
err_immut.kt
err_logical.kt
err_not.kt
err_null.kt
err_redecl.kt
err_type_decl.kt
errors.kt
```

These test cases verify that the compiler correctly identifies invalid source programs.

For example:

```bash
./k0 test_cases/err_immut.kt
```

can be used to test immutable-variable assignment detection.

---

## 🚦 Compiler Exit Codes

The compiler distinguishes between several compilation outcomes.

Based on the final compiler driver:

```text
0 → Successful compilation
1 → Input file could not be opened
2 → Parsing/syntax failure
3 → Semantic/type-checking failure
```

This makes the compiler easier to use from shell scripts or automated tests.

---

## 🔄 Compiler Passes

The final implementation processes a successful source file roughly as follows:

```text
yyparse()
   │
   ▼
Parse Tree
   │
   ▼
buildsyms()
   │
   ▼
Symbol Table Construction
   │
   ▼
checksyms()
   │
   ▼
Name / Semantic Resolution
   │
   ▼
typecheck()
   │
   ▼
Semantic Validation
   │
   ├──── errors ────► stop
   │
   ▼
codegen()
   │
   ▼
Three-Address Code
   │
   ▼
output_ic()
   │
   ▼
.ic File
```

This structure reflects the traditional organization of a compiler frontend.

---

## 🎯 What This Project Demonstrates

This project explores several fundamental compiler-design concepts:

* Lexical analysis
* Regular expressions and tokenization
* Context-free grammars
* LALR parsing
* Shift/reduce ambiguity
* Parse-tree construction
* Automatic semicolon insertion
* Scope management
* Hash-based symbol tables
* Identifier resolution
* Static type systems
* Type inference
* Nullability
* Semantic error detection
* Intermediate representations
* Temporary variables
* Three-address code
* Compiler pipeline design

Rather than relying on an existing compiler framework, the major compiler stages are implemented directly in C.

---

## ⚠️ Limitations

K0 is intentionally a **subset of Kotlin**, not a complete implementation of the Kotlin language.

Some Kotlin language features are unsupported or only partially implemented.

The project primarily focuses on the compiler frontend and intermediate representation rather than producing native machine code or JVM bytecode.

Other limitations include:

* Partial Kotlin standard-library support
* No JVM bytecode generation
* No native executable generation
* Limited type inference compared with Kotlin
* Limited generic-type semantics
* Partial null-safety semantics
* Partial function and expression semantics
* Intermediate code is primarily intended for compiler-course experimentation

---

## 🔮 Possible Future Improvements

The compiler could be extended with:

* x86-64 code generation
* LLVM IR generation
* JVM bytecode generation
* Additional Kotlin syntax
* Improved generic-type checking
* Function overload resolution
* Better type inference
* More complete nullable-type analysis
* Constant folding
* Dead-code elimination
* Common-subexpression elimination
* Control-flow graphs
* Data-flow analysis
* Register allocation
* Additional optimization passes
* Automated regression testing

A natural next step would be translating the existing three-address representation into **LLVM IR** or another executable backend.

---

## 🎓 Academic Context

This repository was developed for:

**CSE 423 — Compilers**

The labs and homework directories document the incremental development of the compiler, from early lexical-analysis exercises through parsing, semantic analysis, type checking, and intermediate-code generation.

The repository is preserved as both an academic project and a demonstration of compiler implementation concepts.

---

## 📄 Disclaimer

This compiler was developed for educational purposes and implements only a subset of Kotlin.

It should not be considered a replacement for the official Kotlin compiler. Its purpose is to demonstrate compiler architecture and implementation techniques, including lexical analysis, parsing, semantic analysis, static type checking, and intermediate-code generation.
