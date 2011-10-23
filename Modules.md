Description of module system.

## Definitions
Modules provide a way to encapsulate programs and manage namespaces. A
*module* is a logical unit containing a set of procedures, variables, etc as a
separate entity. Module is represented by its name which is a *symbol*.

## Requirements

Module system must:

1. Load libraries.
2. Resolve dependencies.
3. Load platform optimized library code.
4. Dump Shen programs with support of platform-specific libraries code.
5. Is implemented as external to Shen library.
6. Implements namespaces.

## Usage

### module

    (module name dependencies
       Code)
  
  `name` is a symbol representing the module's name.
  `dependencies` is a list of modules names, enclosed in square brackets as an
ordinary Shen list, representing module dependencies.

  All symbols in a module excluding cases listed below have prefix `name-`,
where `name` is a module name.

* System functions (`define`, `+`, `reverse`, ...) are left untouched.
* Symbols with prefixes `x-` where `x` is listed as a dependency are left untouched.

*Example:*

    (module mod-one [mod-zero]
       [a b c mod-zero-a mod-two-b])

*Result:*

    [mod-one-a mod-one-b mod-one-c mod-zero-a mod-one-mod-two-b]

***

### namespace

    (namespace prefix exceptions
      Code)
 
  `prefix` is a symbol, representing namespace within the scope of the form.
  `prefix` is attached to symbols within the scope of the form after module
  name prefix. `exceptions` is a list of symbols, which are not prefixed
  neither by module name prefix nor namespace prefix.

*Example:*

    (module mod1 []
      (namespace ns1 [d]
        [a b c d]))

*Result:*

    [mod1-ns1-a mod1-ns1-b mod1-ns1-c d]
