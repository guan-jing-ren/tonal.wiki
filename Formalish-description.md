Keywords
=
Declarations
-
- module
- concept
- class
    - readable
    - writable
    - mutable
- function
    - return
- using
- scope
- cast
- label
- (u16|u32)?R.\*?"().\*?"
- //

Flow control
-
- if
- switch
    - case
    - default
- while
- for
- break
- continue
- goto
- return
- yield
- throw
    - try
    - catch
- operators
    - , @ ...
    - & *
    - () [] {}
    - == != < > <= >= ! && || ^^ & | ^
    - << >> <<= >>=

Special values
-
- any
- new
- delete
- default
- void
- null
- true
- false
- infinity
- nan
- epsilon
- this
- this_function
- this_class
- this_template
- this_file
- this_line
- this_column 
- this_paren
- this_byte
- main

Atom types
=
- bool
- integer
- real
- char
- identifier
- array
- string
- regex
- list

General syntax
=
- atom syntax
    - identifier [\_-[:alpha:]][\_-[:alnum:]*]
    - qualified identifier(\.identifier)+
    - integer (+-)?(0[bodx])?['[:xdigit:]]+?
    - float integer.integer+?e(integer)
    - regex R"regex(\.*)regex"
    - escaped char \\u\[\[\:xdigit:]]{2}  
                   \\U\[\[\:xdigit:]]{4}
- token pack syntax
    - pack ...name
    - unpack name...
- declaration syntax
    - (keyword
            identifier
            (, ...param)
            ...args)
- parameter syntax
    - (concept-or-class ...identifier)
- list syntax
    - (, ...symbols-or-literals)
- combine concepts with logical operators
- do syntax
    - (function ...args)
    - (object.function ...args)
    - (class.function ...args)
    - (module.function ...args)
- variable syntax
    - (concept-or-class identifier ...args)

In-built functions
=
- identifier functions
    - type
    - == !=
    - @
    - overloads
    - module
        - identifiers
    - class
        - params
        - bases
        - members
    - function
        - members
        - params
        - expressions
        - returns
        - yields
    - template
    - scope
    - visibility
    - file line column paren byte_pos
- concept functions
    - ! && || ^^
- list functions
    - extent
    - = ... ()
    - comparison
        - ==
        - !=
        - <
        - \>
        - <=
        - \>=
    - set operations
        - \-
        - ^
        - &
        - |
        - includes
        - merge
    - access
        - front
        - back
        - tail
        - begin
        - end
        - []
    - element operations
        - transform
        - accumulate
        - generate
        - /
        - \+
        - insert
        - remove
        - push_front
        - push_back
        - pop_front
        - pop_back
    - permutations
        - sort
        - partition
        - rotate
        - reverse
    - find  
      min  
      max  
      equals  
      mismatch  
