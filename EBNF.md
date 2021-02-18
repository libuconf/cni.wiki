This page contains Extended BNF as specified in ISO/IEC 14977:1996(E). It is a publicly available standard available from the ISO/IEC Information Technology Task Force (ITTF) website: [direct link to ISO/IEC 14977:1996(E)](https://standards.iso.org/ittf/PubliclyAvailableStandards/s026153_ISO_IEC_14977_1996(E).zip), [list of all publicly available standards](https://standards.iso.org/ittf/PubliclyAvailableStandards/index.html). This format was chosen over Augmented BNF defined in [RFC 5234](https://tools.ietf.org/html/rfc5234) because it allows for exceptions to be specified, which simplifies defining character classes and making extensions greatly.

The matched character set is Unicode. For this purpose, special sequences (sections enclosed in question marks) are defined to always contain [Unicode Regular Expressions as defined by UTS #18](https://www.unicode.org/reports/tr18/).

# `core`

The start rule of this syntax is `cni`.
```ebnf
(*** character classification *************************************************)

(*
as per Perl's / Raku's "\v"
as of Unicode 13.0 this includes:
	U+000A, U+000B, U+000C, U+000D, U+0085, U+2028, U+2029
*)
breaking symbol = ?\p{Line_Break=BK|CR|LF|NL}? ;

whitespace symbol = ?\p{White_Space}? - breaking symbol ;

nonbreaking symbol = ?\p{Any}? - breaking symbol ;

start comment symbol = "#" ;

(* US-ASCII letters and numbers, U+002D Hyphen-Minus, and U+005F Low Line *)
key symbol =
"a" | "b" | "c" | "d" | "e" | "f" | "g" | "h" | "i" | "j" | "k" | "l" | "m" | "n" | "o" | "p" | "q" | "r" | "s" | "t" | "u" | "v" | "w" | "x" | "y" | "z" |
"A" | "B" | "C" | "D" | "E" | "F" | "G" | "H" | "I" | "J" | "K" | "L" | "M" | "N" | "O" | "P" | "Q" | "R" | "S" | "T" | "U" | "V" | "W" | "X" | "Y" | "Z" |
"0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" | "-" | "_" ;

value symbol = nonbreaking symbol - (whitespace symbol | start comment symbol) ;

raw value symbol = ?\p{Any}? - "`" ;

assignment symbol = "=" ;

(*** document structure *******************************************************)

(* a document contains zero or more lines *)
cni = { statement } ;

(* line breaks are matched by <optional comment> *)
statement = optional comment
          | header, optional comment
          | key, { " " }, assignment symbol, { " " }, value, optional comment
          | key, { " " }, assignment symbol, { " " }, raw value, optional comment
          ;

(* Also contains the line breaks. *)
optional comment = [ { horizontal whitespace symbol }, start comment symbol, { nonbreaking symbol } ], vertical whitespace symbol ;

header = "[", [ key ], "]" ;

(* a key may not be empty, thus the exception with empty right hand side *)
key = { key symbol }-, { ".", key } ;

(* a value may not end with whitespace *)
value = [ { {value symbol}, {whitespace symbol} }, value symbol ] ;

(* a raw value may not contain Grave accents, only escaped as "``" *)
raw value = "`", { { raw value symbol }, "``" }, "`" ;
```

# extensions
In the following are the extensions as of draft 2 of the companion document. These syntaxes are only amendments to be applied to the `core` syntax. If a meta-identifier is defined again, this means that the definitions-list contains more alternatives (cf. § 5.1 of ISO/IEC 14977:1996(E), esp. the NOTES section).

## `ini`
```ebnf
(* Additionally allow Semicolon *)
start comment symbol = ";" ;
```

## ext `flexspace`
```ebnf
any space = { { whitespace symbol }, { breaking symbol } } ;

(* additionally allow whitespace between brackets and section name *)
header = "[", any space, [ key, any space ], "]" ;

(*
additionally allow arbitrary white space (not only spaces) before and after
equal sign
*)
statement = key, { any space }, assignment symbol, { any space }, value, optional comment
          | key, { any space }, assignment symbol, { any space }, raw value, optional comment
          ;
```

## ext `tabulation`
```ebnf
(* additionally allow whitespace before statements *)
cni = { { whitespace symbol } stmt } ;
```

## ext `more-keys`
```ebnf
key symbol = ?\p{Any}? - ( whitespace symbol | breaking symbol | start comment symbol | assignment symbol | "[" | "]" | "`" ) ;
```