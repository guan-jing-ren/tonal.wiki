known_symbol

default_constructible
default_destructible // Destroy by setting to default

null_constructible
null_destructible // Destroy by setting to null
null_comparable

block_constructible // Implies memberwise
block_destructible // Implies memberwise

destructible
movable
copyable
assignable
comparable

memberwise_constructed
memberwise_copied
memberwise_moved
memberwise_compared
memberwise_destroyed

referenceable
dereferenceable

local // eg, check if lambda has local/stack ref capture
global  // eg, check if function accesses global variable
literal // implies !mutable
temporal

readable
    (readable name type all-or-self-or-derived-or-list-or-module)
writable
    (writable name type all-or-self-or-derived-or-list-or-module)
mutable
    (mutable name type all-or-self-or-derived-or-list-or-module)
modified

aggregate
homogenous
size // Number of bytes, or unknown
extent // Number of elements, or unknown
alignment // Number of bytes, or unknown
type // Remove reference, remove qualifier
element // Remove homogenous aggregate
dispatching
overridable

program structure
  module // .decl for declaration, .desc for description
  concept // non-polymorphic by default
  class // non-reference by default
  function // non-dispatching, non-resumable, non-throwing, pure by default
  scope
  expression
  symbol

syntactic categories
  integral,
  floating,
  enum/name/symbol,
  reference, address,
  array, tuple, list, string, range

...name // variadic variable name
(@ name) // -> "name"
(string varname (@ concept)) // varname -> "concept" (implied literal)
((literal string) varname (@ concept)) // varname -> "concept" (strictly literal)
(concept-or-class name) // variable declaration
(, a b c) // define list
(, a b c)... // expand list in place
(concept name ...operations)
(function name-or-capture-list
    ...concept-or-class-or-variable
    (returns concept-or-class)
    ...function-body)
(concept-name all-or-some variable ...variables) // Choose concept
(concept-name variable) // Inherit concept
(concept-name ...concept-name concept-or-class-name) // Concatenate concepts
(concept any)
(concept integral

    // Concept properties
    (function bits
        (returns
            (literal integral)))
    (function size
        (returns
            (literal integral)))
    (function alignment
        (returns
            (literal integral)))
    (function max
        (returns
            (literal integral)))
    (function min
        (returns
            (literal integral)))
    (function signed
        (returns
            (literal boolean)))

    // Concept construction
    (function integral
        null
        (returns
            (literal integral)))
    (function integral
        default
        (returns
            (literal integral)))
    (function integral
        (integral arg)
        (returns
            ((literal arg) integral)))

    // Concept assignment
    (function =
        (integral arg))

    // Concept destruction
    (function ~integral null)

    // Concept operations
    (function +
        (integral arg)
        (integral ...args)
        (returns
            ((literal all arg args...) integral))))
(cast concept-name var)
(cast concept-name concept-name)
(cast concept-name class-name)
(function +
    (integral ...summand)
    (returns integral))

// Different kinds of visibilies
// Special friends: any, derived, owned
((readable ...friends) (writable ...close-friends))
((readable writable) any)
((readable any) (writable ...friends))

(class class-name
    (, ...concept-or-class-or-literal)

    // eg, private members
    ((readable writable) class-name
        (concept-or-class ...members))
    ((readable ...friends)
        (concept-or-class ...members))

    (using member member-or-function))

(using module-name)
(using module-name ...names)

(if ((literal bool) true) // only evaluate true branch
    (...)
    (...))

(if ((literal bool) false) // only evaluate false branch
    (...)
    (...))

(while ((literal bool) true)
    (...)) // check for break

(while ((literal bool) false)
    (...)) // don't evaluate loop

(for begin end
    (...)) // don't evaluate loop if ((literal bool) (== begin end))

/////////////////////////////////////////////////////////////////////

A function is literal when it is
  1. called with literal object arguments
  2. accesses only local objects, and
    2a. non-mutable global objects
  3. only calls functions that meet criteria 2 and 2a
    3a. includes constructors
    3b. includes allocations

An object is literal when it is
  1. a list
  2. contains literal members
  3. constructed with literal functions

All literal objects are evaluated at compile time.
Literal object evaluation occurs for objects supplied as concept arguments.
Literal evaluation continues until all referenced entities no longer contains generated lists.

/////////////////////////////////////////////////////////////////////

Capabilities as zero-cost concepts or policies
  - Small-object-optimization
  - Copy-on-write
  - Object layout
  - Allocator
  - Event (same as logging and condition handling? ie, using aspect oriented programming or compile-time hooks?)
  - State transitions
  - Versioning