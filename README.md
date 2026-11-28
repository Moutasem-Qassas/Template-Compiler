# Template Compiler — Flask / Jinja front end in Java + ANTLR

The front end of a compiler for a small Flask web app: it lexes and parses the app's
**Python subset**, its **Jinja templates** (HTML with embedded `{{ }}` / `{% %}`) and its
**CSS**, builds a typed **AST** for each, fills a **symbol table**, and renders every AST as
a Graphviz diagram.

Written in Java with ANTLR 4. Compilers course project — Damascus University.

## What it does

- **Four ANTLR grammars** (lexer + parser each): Python subset, Jinja template, HTML and CSS.
- **Indentation-aware lexing.** `PythonIndentingLexer` wraps the generated lexer and emits
  `INDENT` / `DEDENT` tokens, the same way CPython handles blocks.
- **Typed AST, separate from the parse tree.** Builder visitors (`PythonAstBuilder`,
  `TemplateAstBuilder`, `CssAstBuilder`) turn ANTLR parse trees into ~35 AST node classes
  (functions, decorators, comprehensions, Jinja statements, HTML elements, CSS rules…).
- **Visitor pattern** over the AST: a pretty-printer, a Graphviz `.dot` exporter, and a
  scoped symbol-table builder (`SymbolTableVisitor`).
- **Sample input:** a small product-catalogue Flask app (`app.py`, three templates, one
  stylesheet). Generated AST diagrams are in `src/compiler/main/output/`.

```
source ─► ANTLR lexer ─► parser ─► parse tree ─► AST builder ─► AST ─┬─► PrintVisitor
                                                                    ├─► AstDiagramVisitor (.dot / .png)
                                                                    └─► SymbolTableVisitor
```

## Project structure

```
src/compiler/grammar/   .g4 grammars
src/compiler/parser/    ANTLR-generated lexers and parsers
src/compiler/lexer/     PythonIndentingLexer
src/compiler/ast/       AST node classes and visitors
src/compiler/visitors/  parse tree → AST builders
src/compiler/symbol/    Scope, Symbol, SymbolTableVisitor
src/compiler/main/      TestMain, sample Flask app, generated diagrams
```

## Run

ANTLR is bundled in `lib/`, so no build tool is needed:

```bash
javac -cp lib/antlr-4.13.2-complete.jar -d out $(find src -name "*.java")
java -cp out:lib/antlr-4.13.2-complete.jar compiler.main.TestMain
```

On Windows, use `;` instead of `:` in the classpath. Or open the project in IntelliJ IDEA
and run `compiler.main.TestMain`.
