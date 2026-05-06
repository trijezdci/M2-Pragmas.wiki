# Pragma Facilities

Pragmas are non-semantic directives &mdash; instructions to the language processor to control or influence the compilation process but do not alter the semantics of the compiling source code.

This specification distinguishes two kinds:
* standard pragmas
* implementation defined pragmas

**Standard Pragmas** are compiler independent, designed to be portable.

**Implementation Defined Pragmas** are specific to the language processor and thus non-portable.

## Pragma Symbol Naming ##
* Pragma symbols of standard pragmas are always in all-uppercase
* Pragma symbols of implementation defined pragmas may **not** be in all-uppercase
* Denoters of implementation defined pragmas are qualified with an implementation prefix.
* Implementation prefix and denoters follow the syntax of `StdIdent`.


## Standard Pragmas ##

### Pragma MSG ###


### Pragma TEST ###


### Pragma PRESETS ###

The `PRESETS` pragma represents a directive to read and apply compiler settings from an external pragma file. It may be placed anywhere before or after a token in a compilation unit. The pragma lists one or more pragma files without their suffixes. A compile time warning shall be emitted if any given pragma file cannot be found. A compiler switch may be provided to promote the warning to an error.

```antlr
presetsPragma := ’<*’ PRESETS '=' identList ’*>’ ;
```

```Modula-2
MODULE Main; <*PRESETS=common, fooproj*>
```

A pragma file may contain any number of block comments and any number of implementation defined pragmas for compiler settings,
in any order, but not any other syntax.

```antlr
pragmaFile := ( blockComment* implDefinedPragma* )* ;
```

The filename of a pragma file consists of its basename, the short identifier of the language processor and a suffix identifying the file as a pragma file. Each supporting language processor shall automatically select pragma files whose implementation identifier matches that of the processor.

```antlr
pragmaFileName := basename '.' compilerID '.prag' ;
```


### Pragma INLINE ###

An `INLINE` pragma may be placed before the semicolon that terminates a procedure header. It represents a request to inline calls to a procedure so marked. The request is a mandate for functions that return a property. Other requests may be declined, but should generally be fulfilled within reason*. When a request is declined, a compile time informational message shall be emitted.

```antlr
inlinePragma := ’<*’ INLINE ’*>’ ;
```

```Modula-2
(*Macro*) PROCEDURE colour ( point : Point ) : Colour <*INLINE*>;
```

[*] The implementors of a compiler backend generally know better when to optimise than the users of their product.


### Pragma NOINLINE ###

Pragma `NOINLINE` represents a _mandate_ that a procedure shall not be inlined. It must appear both in the procedure's definition and declaration. The use of pragmas `INLINE` and `NOINLINE` with any given procedure is mutually exclusive.

```antlr
noinlinePragma := ’<*’ NOINLINE ’*>’ ;
```

```Modula-2
PROCEDURE Draw ( point : Point ) <*NOINLINE*>;
```

### Pragma OUT ###

Pragma `OUT` represents a *promise to write* to a formal `VAR` parameter `v` marked by the pragma within in the header of a procedure `p` as an `OUT` parameter. The promise is kept if the language processor can prove that `v` is written to with the
body of `p` in every possible runtime scenario, either by assignment or by passing `v` to an `OUT` parameter in a procedure call
other than via procedure variable. A compile time warning shall be emitted if the promise is not kept. A compiler switch may be provided to promote the warning to an error.

```antlr
outPragma := ’<*’ OUT ’*>’ ;
```

```Modula-2
PROCEDURE Init ( VAR i : INTEGER <*OUT*> );
```


### Pragma GENERATED ###


### Pragma FORWARD ###

Pragma `FORWARD` represents a forward declaration of an identifier. It may be placed anywhere type or procedure declarations
are legal. It should be the only such means in single-pass compilers and any occurrences shall be silently ignored by multi-pass processors without any further analysis of the pragma body. Only type and procedure identifiers may be forward declared.

```antlr
forwardPragma := '<*' FORWARD identList '*>' ;
```

```Modula-2
<*FORWARD ListNode*>
TYPE ListNodePtr = POINTER TO ListNode;
TYPE ListNode = RECORD data : Foo; nextNode : ListNodePtr END;
```


### Pragma ENCODING ###


### Pragma ALIGN ###


### Pragma PADBITS ###


### Pragma NORETURN ###

Pragma `NORETURN` marks a regular procedure as non-returning. It represents a promise never to return in any runtime scenario. A compile time warning shall be emitted if the language processor cannot prove that the promise is kept. A compiler switch may be provided to promote the warning to an error.

```antlr
lowLatencyPragma := ’<*’ LOWLATENCY ’*>’ ;
```

```Modula-2
VAR foo : INTEGER <*LOWLATENCY*>;
```


### Pragma PURITY ###


### Pragma SINGLEASSIGN ###

Pragma `SINGLEASSIGN` marks a variable as a single-assignment variable. Such a variable should be assigned to only once in every possible runtime scenario. A compile time warning shall be emitted for any violation the language processor detects. A compiler switch may be provided to promote the warning to an error.

```antlr
singleAssignPragma := ’<*’ SINGLEASSIGN ’*>’ ;
```

```Modula-2
VAR foo : INTEGER <*SINGLEASSIGN*>;
```


### Pragma LOWLATENCY ###

Pragma `LOWLATENCY` marks a local variable as latency critical. It represents a *suggestion* to the language processor to map the variable to a processor register. An informational compile time message shall be emitted if the suggestion is not followed.

```antlr
lowLatencyPragma := ’<*’ LOWLATENCY ’*>’ ;
```

```Modula-2
VAR foo : INTEGER <*LOWLATENCY*>;
```


### Pragma VOLATILE ###

Pragma `VOLATILE` marks a global variable as volatile. By marking a variable volatile, the author states that its value may change during the lifetime of a program even if no write access can be deduced from source code analysis. An implementation shall neither eliminate any variable so marked, nor shall it emit any unused variable warning for any variable so marked.

```antlr
volatilePragma := ’<*’ VOLATILE ’*>’ ;
```

```Modula-2
VAR foo : INTEGER <*VOLATILE*>;
```


### Pragma ISSUE ###


### Pragma DEPRECATED ###

A `DEPRECATED` pragma may follow the identifier of a constant, type, variable, procedure or function definition or declaration and marks the identifier deprecated. When such an identifier is used, a compile time warning is issued. A compiler switch may be provided to promote the warning to an error.

```antlr
deprecatedPragma := ’<*’ DEPRECATED ’*>’ ;
```

```Modula-2
PROCEDURE Foo <*DEPRECATED*> ( bar : Bar );
```

### Pragma PRIVATETO ###

A `PRIVATETO` pragma may follow the identifier in the header of a definition module and marks the module for private use by modules listed in its body. When such a module is imported by any module not listed, a compile time warning is emitted. A compiler switch may be provided to promote the warning to an error.

```antlr
privateToPragma := ’<*’ PRIVATETO '=' identList ’*>’ ;
```

```Modula-2
INTERFACE MODULE Filesys0 <*PRIVATETO=Filesys*>;
```


### Pragma ADDR ###

Pragma `ADDR` maps a procedure or a global variable to a fixed memory address.

```antlr
addrPragma := ’<*’ ADDR '=' constExpr ’*>’ ;
```

```Modula-2
PROCEDURE Reset <*ADDR=0x12*>;
```


### Pragma FFI ###
An `FFI` pragma may follow the module identifier in the header of a definition module and establishes the calling
convention of the specified foreign API, language and its execution environment for the module.

```antlr
FFIPragma := ’<*’ FFI ’=’ ForeignAPISpecifier ’*>’ ;

ForeignAPISpecifier := ’"C"’ | ’"CLR"’ | ’"JVM"’ ;
```

```Modula-2
(* Interface to the C stdio library *)
INTERFACE MODULE CStdIO <*FFI="C"*>;
```


### Pragma FFIDENT ###

An `FFIDENT` pragma may follow the identifier of a constant, type, variable, procedure or function definition or
declaration to map the identifier to the foreign API identifier specified in the pragma body.

```antlr
FFIdentPramga := ’<*’ FFIDENT ’=’ ForeignIdentifier ’*>’ ;

alias ForeignIdentifier = QuotedLiteral ;
```

```Modula-2
(* Interface to an OpenVMS SMG library routine *)
PROCEDURE PasteVirtualDisplay <*FFIDENT="SMG$PASTE_VIRTUAL_DISPLAY"*>
  ( displayID, pasteboardID : INTEGER; row, column : INTEGER ) : CARDINAL;
```


## Implementation Defined Pragmas ##

Implementation defined pragmas are specific to a language processor and should therefore be ignored by other language processors. An implementation defined pragma is preceded with an implementation specific prefix in order to distinguish it from other implementation defined pragmas for other processors that may use the same pragma symbol. When a processor does not understand an implementation defined pragma it will emit an informational message. A compiler switch may be provided to promote the warning to a warning, error or fatal error message.

```antlr
ImplDefinedPragma :=
  ’<*’ ( implPrefix ’.’ )? pragmaSymbol ( ’=’ constExpr )? ’*>’ ;

alias implPrefix, pragmaSymbol = <implementation-defined> ; /* follows StdIdent syntax */
```

Use of an implementation defined pragma of a fictional compiler is shown below:

```Modula-2
<*JollyM2.UnrollLoops=TRUE*>
FOR plane IN array DO
  FOR row IN plane
    DO FOR col IN row DO
      ...
    END (* FOR *)
  END (* FOR *)
END; (* FOR *)
<*JollyM2.UnrollLoops=FALSE*>
```
