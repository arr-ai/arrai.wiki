Arr.ai Macros Design Doc

## Background

Arrai is designed for data transformation. Macros are a powerful tool for data transformation, allowing transformation of the code that transforms the data.

## Summary

Arrai supports macros through:

A data structure representing a macro: (@macro: (@grammar: (@rules: {...}, ...), @transform: (<rule>: \ast ..., <rule>: \ast ...), ...)
Syntax to represent invocation of a macro: curly braces following a macro tuple, like (@macro: ...){...}
A parser rule to identify macro invocations in source code: matching the pseudo-pattern macro[rule]?{body}
Parsing the macro body: according to the @grammar to produce an AST, during the parse of the outer program
Transformation of the parsed macro body: applying the appropriate @transform function to the parsed body's AST before continuing parsing of the outer program

Macros are used primarily to create syntactic sugar within Arrai, allowing domain-specific representations of data to be embedded within Arrai source code.

## Concepts

Lexer: The first component of a compiler:
Converts text (typically a source code file) into an array of "tokens", each with a type and value.
Contains rules (a sub-grammar) describing how tokens can be constructed.
This is typically implemented with a DFA, and a set of regular expressions describing the tokens. The DFA consumes the input, determines whether it conforms to the token rules, and along the way invokes callbacks to record the detected tokens. The lexer finally outputs the recorded tokens.
The state of the DFA at a given time determines what subsequent tokens are allowed.
Parser: The second component of a compiler:
Validates the context of the tokens, for example that they appear in a sequence allowed by the grammar.
Contains rules (a sub-grammar) describing how tokens can be combined and what should happen when they are.
Compiler: a combination of lexer and parser that converts a program's source code into an executable form.
(Programming) Language: a collection of instructions for interacting with a computer. Contains syntax and semantics.
Domain-specific language (DSL): a language designed specifically to represent concepts in a particular domain more elegantly than a general-purpose language would.
Grammar: A set of rules describing the form of valid source code (i.e. that which could be executed).
Rule: In the context of a grammar, a rule describes the structure of one element of a program, in terms of a combination of other rules or terms.
Term: In the context of a grammar, a term is 
Syntax: A set of rules for a language describing what combination of symbols is considered a valid program in that language.
Backus–Naur form (BNF): a common notation technique for specifying a grammar (describing a syntax). Has various forms, including extended (EBNF) and augmented (ABNF). Arrai uses a custom "omega" form (ωBNF).
Program: a collection of logical statements. some source code that conforms to the grammar.
Source code: plain text (or bytes) that describe a program, requiring parsing to be executed.
Abstract syntax tree (AST): a tree structure containing the content of a program, where each node represents a construct in the source code.
Transformation: In this context, the conversion of some data into some other data. In Arrai, code is just data (it is represented the same way), and thus it can be transformed like other data. Since Arrai is designed for data transformation, it is very good at this.
Macro: In general, a macro is a fragment of code that is substituted for some other code via some transformation.
Macros in C are simple string replacements which the compiler can do easily.
Macros in Lisp allow the execution of logic (written in Lisp) to determine the replacement value. Arrai is like Lisp in this regard.
At the end of the day, macros are really just functions, but the time at which they're evaluated grants them more flexibility and power. Because they transform code before it is executed, they can transform syntax that is convenient but otherwise invalid into the equivalent valid syntax.
The ability to add custom syntax to a language enables users to write cost that is simpler and safer than what would be possible with just the core language. This is valuable because core languages tend to change very slowly to remain stable and useful to a broad audience.
However when writing macros (as opposed to functions) you are now a language designer, and have additional responsibilities, such as preserving familiar syntax and expectations around compatibility with other language features.

## Use Cases

Essentially macros can be used to add new features to a language. These can include:
syntactic sugar for existing language features
entirely new capabilities and control flows
limitations on usage of certain APIs to prevent predictable bugs

Some specific use cases for Arrai are:
Allow embedding within Arrai code of literal values that are evaluated as tuples at runtime.
Dates and times: //time{31-05-2020} ⇒ (day: 31, month: 05: year: 2020)
TODO: more examples
Allow embedding within Arrai code of code in other languages.
Go (TODO: not quite like this): \sysl sysl.things => \thing //go{log.Printf("Did %s", ${thing})}

WIP:

//grammar.parse(//grammar.lang.wbnf("num -> \d+;")) (edited)
{:grammar.lang.wbnf.grammar: num -> \d+; :}
let g = {:grammar.lang.wbnf.grammar: num -> \d+; :}; {:g.num:123:}
macro{abc}
{:macro.<default>:abc:}
macro[rule]{abc}
//time{2010-01-01T20:45:00}
//time[date]{2010-01-01}
//time[date:',']{2010-01-01,2020-03-04} (edited)
(rules: {…})
(@grammar: (rule: {…}))
(@macro: (grammar: …, transform: …))
//time[date]{2010-01-01} = (year: 2010, month: 1, day: 1)
(@macro: (grammar: …, transform: (iso8601: \ast ..., date: \ast ...)))
//time = (@macro: (grammar: …, transform: (iso8601: \ast ..., date: \ast ...)))
(@macro: (grammar: …, transform: (iso8601: \ast ..., date: \ast ...))){2020-01...}

## References

### Lisp Syntax

In Lisp, ~everything is a list. In particular, both the source code and the executable code produced by the compiler are lists, so macros can transform code by transforming lists - something Lisp is very good at.
Quasiquotes are a simple, powerful string templating syntax within which variables and values can be spliced, with or without first evaluating (and perhaps transforming) them.
Great summary @ 2:03:30 after 2 hours of exploring macros in Lisp