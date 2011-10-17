Description of module system.

## Requirements
### Module system must:
1. Load of libraries
2. Resolve dependencies
3. Load platform optimized library code
4. Dump Shen programs with support of platform-specific libraries code
5. Is implemented as an external to Shen library
6. Implements namespaces

## Usage

`(module name dependencies
  Code)`
  
  `name` is a symbol, representing the name of module.
  `dependencies` is a list of modules names, enclosed in square bracets as ordinary Shen list, representing module dependencies.

  All symbols in module (except special cases: system functions and so on) get prefix `name-`, where `name` is a module name.

  Example:
  `(module mod1 []
     [a b c])`

    result:
    `[mod1-a mod1-b mod1-c]`


`(namespace prefix exceptions
  Code)
 
  `prefix` is a symbol, representing namespace within the scope of the form. `prefix` is attached to symbols within the scope of the form after module name prefix.
  `exceptions` is a list of symbols, which are not prefixed neither by module name prefix nor namespace prefix.

   Example:
   `(module mod1 []
     (namespace ns1 [d]
       [a b c d]))`

    result:
    `[mod1-ns1-a mod1-ns1-b mod1-ns1-c d]`



## Architecture
1. Module syntax processor
2. 

