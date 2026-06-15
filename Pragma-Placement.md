## Terminology

### Pragma Block

The largest unit of composition for pragmas is the _pragma block_.
A _pragma block_ consists of an opening and closing delimiter and a _pragma body_.

```antlr
pragmaBlock := '<*' pragmaBody '*>' ;
```

### Pragma Body

The _pragma body_ consists of one or more _pragma clauses_. There are three categories: standalone clauses, combinable clauses and implementation defined clauses.

```antlr
pragmaBody := standalonePragmaClause | pragmaClauseSeq | implDefPragmaClause ;
```

### Pragma Clause

A _pragma clause_ is the smallest unit of composition for pragmas. It consists of one or more tokens that encode the pragma's semantic information.

## Pragma Grouping

### Standalone Pragmas

A pragma clause that may not be placed together with other clauses in a single pragma block is called a _standalone pragma clause_. Standalone pragma clauses are:

ENCODING, ENDFWD, FORWARD, GENERATED, MSG, PRESETS, TELL, TICKET, UNSET and VARIANT.


### Multi-Clause Pragmas

A pragma clause that may be placed together with other clauses in a single pragma block is called a _combinable pragma clause_. Combinable pragma clauses are:

ABI, ADDR, ALIGN, ARC, BORROWER, CONTIGUOUS, DEPRECATED, DETM, FFI, FFIDENT, GC, IN, INLINE, LEADBITS, LOWLATENCY, MEMALIGN, NOINLINE, NORETURN, OUT, OWNER, PACKED, PADBITS, PRIVATETO, PURE, RELEASE, RESIDENT, RETAIN, SINGLEASSIGN, VOLATILE and WEAK.


### Adjacent Pragma Blocks

...

## Pragma Placement By Scope

### File Scope

Pragmas with [file scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#file-scope) may be placed strictly in order

(1) [**`ENCODING`**](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#pragma-encoding),
(2) [**`VARIANT`**](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#pragma-variant),
(3) [**`GENERATED`**](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Specification#pragma-generated)

possibly before or after a comment, but **always before** the module header.


### Module Scope

Pragmas with [module scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#module-scope) may be placed at the end of the module header **before** the terminating semicolon.


### Constant Scope

Pragmas with [constant scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#constant-scope) may be placed at the end of a constant definition **before** the terminating semicolon.


### Variable Scope

Pragmas with [variable scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#variable-scope) may be placed at the end of a variable definition **before** the terminating semicolon.


### Array Scope

Pragmas with [array scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#array-scope) may be placed at the end of an array type definition **before** the terminating semicolon.


### Record Scope

Pragmas with [record scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#record-scope) may be placed at the end of a record type definition's header **before** the field list sequence.


### Field List Scope

Pragmas with [field list scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#field-list-scope) may be placed at the end of a record field list **before** the separating semicolon, or the record's terminating `END`.


### Field List Item Scope

Pragmas with [field list item scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#field-list-item-scope) may be placed after a field's identifier **before** a separating comma, or the identifier list's terminating colon.


### Procedure Type Scope

Pragmas with [procedure type scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#procedure-type-scope) may be placed at the end of a procedure type definition **before** the terminating semicolon.


### Formal Type List Scope

Pragmas with [formal type list scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#formal-type-list-scope) may be placed at the end of a formal type list **before** the separating semicolon or the terminating closing parenthesis.


### Formal Type List Item Scope

Pragmas with [formal type list item scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#formal-type-list-item-scope) may be placed after a formal type's identifier **before** a separating comma or the formal type list's terminating closing parenthesis.


### Other Type Scope

Pragmas with any [other type scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#other-type-scope) may be placed at the end of the type definition **before** the terminating semicolon.


### Procedure Scope

Pragmas with [procedure scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#procedure-scope) may be placed at the end of a procedure header **before** the terminating semicolon.


### Parameter List Scope

Pragmas with [parameter list scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#parameter-list-scope) may be placed at the end of a formal parameter list **before** the separating semicolon or the terminating closing parenthesis.


### Parameter List Item Scope

Pragmas with [parameter list item scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#parameter-list-item-scope) may be placed after a parameter's identifier **before** a separating comma or the parameter list's terminating closing parenthesis.


### Point-Forward Scope

Pragmas with [point-forward scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#point-forward-scope) may be placed anywhere within the module body where an import, a declaration or definition, a statement or a comment may appear


### No Scope

Pragmas [without scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#no-scope) may be placed anywhere within a source file, after any and all pragmas with file scope, anywhere an import, a declaration or definition, a statement or a comment may appear.

