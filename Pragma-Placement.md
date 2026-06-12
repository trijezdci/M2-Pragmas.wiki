### File Scope

Pragmas with file scope may be placed strictly in order

(1) `ENCODING`, (2) `VARIANT`, (3) `GENERATED`

possibly before or after a comment, but **always before** the module header.


### Module Scope

Pragmas with module scope may be placed at the end of the module header **before** the terminating semicolon.


### Constant Scope

Pragmas with constant scope may be placed at the end of a constant definition **before** the terminating semicolon.


### Variable Scope

Pragmas with variable scope may be placed at the end of a variable definition **before** the terminating semicolon.


### Array Scope

Pragmas with array scope may be placed at the end of an array type definition **before** the terminating semicolon.


### Record Scope

Pragmas with array scope may be placed at the end of a record type definition's header **before** the field list sequence.


### Field List Scope

Pragmas with field list scope may be placed at the end of a record field list **before** the separating semicolon, or the record's terminating `END`.


### Field List Item Scope

Pragmas with field list item scope may be placed after a field's identifier **before** a separating comma, or the identifier list's terminating colon.


### Other Type Scope

Pragmas with type scope may be placed at the end of the type definition **before** the terminating semicolon.


### Procedure Scope

Pragmas with procedure scope may be placed at the end of the procedure header **before** the terminating semicolon.


### Parameter List Scope

Pragmas with parameter list scope may be placed at the end of a formal parameter list **before** the separating semicolon or the terminating closing paranthesis.


### Parameter List Item Scope

Pragmas with parameter list item scope may be placed after a parameter's identifier **before** a separating comma or the parameter list's terminating closing parenthesis.


### Point-Forward Scope

Pragmas with point-forward scope may be placed anywhere within the module body where an import, a declaration or definition, a statement or a comment may appear


### No Scope

Pragmas without scope may be placed after anywhere within a source file, after any and all pragmas with file scope, anywhere an import, a declaration or definition, a statement or a comment may appear.

