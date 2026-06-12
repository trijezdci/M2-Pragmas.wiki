A pragma annotates a syntactic entity is is associated with. The pragma is said to have the scope of the syntactic entity. There are 14 categories.

[File Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#file-scope),
[Module Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#module-scope),
[Constant Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#constant-scope),
[Variable Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#variable-scope),
[Array Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#array-scope),
[Record Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#record-scope),
[Field List Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#field-list-scope),
[Field List Item Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#field-list-item-scope),
[Other Type Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#other-type-scope),
[Procedure Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#procedure-scope),
[Parameter List Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#parameter-list-scope),
[Single Parameter Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#single-parameter-scope),
[Point-Forward Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#point-forward-scope),
[No Scope](https://github.com/trijezdci/M2-Pragmas/wiki/Pragma-Scopes#no-scope).

### Overview
![pragma scope table](https://github.com/user-attachments/assets/644f0d7c-ff8c-48d0-b338-d30409bc0891)


### File Scope

Pragmas with file scope apply to the entire file. The following pragmas **always** have file scope:
 
`ENCODING`, `VARIANT` and `GENERATED`.


### Module Scope

Pragmas with module scope apply to the module. The following pragmas **always** have module scope:

`PRIVATETO`, `GC`, `ARC`, `ABI` and `FFI`.

Whereas the following pragmas **may** have module scope, depending on their placement.

`DEPRECATED` and `ALIGN`.


### Constant Scope

Pragmas with constant scope apply to a constant.

Pragma `DEPRECATED` may have constant scope, depending on its placement.


### Variable Scope

Pragmas with variable scope apply to a variable. The following pragmas **always** have variable scope:

`ADDR`, `SINGLEASSIGN` and `VOLATILE`.

The following pragmas **may** have variable scope, depending on their placement.

`ALIGN`, `BORROWER`, `DEPRECATED`, `FFIDENT`, `LOWLATENCY` and `OWNER`.


### Array Scope

Pragmas with array scope apply to an array type. The following pragmas **may** have array scope, depending on their placement.

`ALIGN` and `DEPRECATED`.


### Record Scope

Pragmas with record scope apply to a record type. The following pragmas **always** have record scope:

`LEADBITS` and `PACKED`.

The following pragmas **may** have record scope, depending on their placement.

`ALIGN` and `DEPRECATED`.


### Field List Scope

Pragmas with field list scope apply to a record field list. The following pragmas **may** have field list scope, depending on their placement.

`ALIGN`, `DEPRECATED` and `PADBITS`.


### Field List Item Scope

Pragmas with field list item scope apply to a single record field within a field list. The following pragmas **may** have field list item scope, depending on their placement.

`ALIGN`, `DEPRECATED` and `PADBITS`.


### Other Type Scope

Pragmas with type scope apply to any type other than record types. The following pragmas **may** have type scope, depending on their placement.

`ALIGN` and `DEPRECATED`.


### Procedure Scope

Pragmas with procedure scope apply to a procedure. The following pragmas **always** have record scope:

`DETM`, `INLINE`, `NOINLINE`, `NORETURN`, `PURE`, `RELEASE`, `RETAIN` and `WEAK`.

The following pragmas **may** have procedure scope, depending on their placement.

`ADDR`, `FFIDENT`, and `DEPRECATED`.


### Parameter List Scope

Pragmas with parameter list scope apply to a procedure's formal parameter list. The following pragmas **may** have parameter list scope, depending on their placement.

`BORROWER`, `IN`, `LOWLATENCY`, `OUT` and `OWNER`.


### Parameter List Item Scope

Pragmas with parameter list item scope apply to a single parameter within a procedure's formal parameter list. The following pragmas **may** have parameter list item scope, depending on their placement.

`BORROWER`, `IN`, `LOWLATENCY`, `OUT` and `OWNER`.


### Point-Forward Scope

Pragmas with point-forward scope apply from the point forward where they are placed. The following parameters **always** have point-forward scope:

`FORWARD`, `PRESETS`, and `UNSET`.


### No Scope

Pragmas without scope do not apply to any syntactic entity. The following pragmas are **always** without scope:

`MSG`, `TELL` and `TICKET`.
