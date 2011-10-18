Description of module system.

## Requirements
Module system must:

1. Load libraries
2. Resolve dependencies
3. Load platform optimized library code
4. Dump Shen programs with support of platform-specific libraries code
5. Is implemented as an external to Shen library
6. Implements namespaces

## Usage

**module**

    (module name dependencies
       Code)
  
  `name` is a symbol, representing the name of module.
  `dependencies` is a list of modules names, enclosed in square bracets as ordinary Shen list, representing module dependencies.

  All symbols in module (except special cases: system functions and so on) get prefix `name-`, where `name` is a module name.

  `module` form is top-level form.

*Example:*

    (module mod1 []
       [a b c])

*Result:*

    [mod1-a mod1-b mod1-c]

**subnamespace**

    (subnamespace prefix exceptions
      Code)
 
  `prefix` is a symbol, representing namespace within the scope of the form. `prefix-` is attached to symbols within the scope of the form after module name prefix.
  `exceptions` is a list of symbols, which are not prefixed neither by module name prefix nor subnamespace prefix.

*Example:*

    (module mod1 []
      (subnamespace ns1 [d]
        [a b c d]))

*Result:*

    [mod1-ns1-a mod1-ns1-b mod1-ns1-c d]

**namespace-synonyms**

    (namespace-synonyms (name alias
                         name1 alias1 ... )
      Code)

  `name` is a symbol, which represents namespace original name, and `alias` is a symbol, representing namespace alias. In all symbols, beginning with `alias-`, `alias-` will be replaced by `name-`.

*Example:*

    (module mod1 []
      (subnamespace ns1 [a b]
        (namespace-synonyms (name1 n1
                             name2 n2)
          [a b c d n1-e n2-f])))

*Result:*

    [a b mod1-ns1-c mod1-ns1-d name1-e name2-f]

**from-namespace**

    (from-namespace name symbols
      Code)

  `name` is a symbol, which represents namespace name or alias (defined in upper `namespace-synonym`), and `symbols` is a list of symbols, which will be prepended by original namespace name.

*Example:*

    (module mod1 []
      (subnamespace ns1 [a b]
        (from-namespace name1 [e f]                             
          [a b c d e f])))

*Result:*

    [a b mod1-ns1-c mod1-ns1-d name1-e name1-f]


**not-in-namespace**

    (not-in-namespace
      Code)

  `not-in-namespace` discards all symbols prefixing rules (introduced by upper module, subnamespace etc, forms) within its scope.

*Example:*

    (module mod1 []
      (subnamespace ns1 [a b]
        (from-namespace name1 [e f]
          [a b c d e f (not-in-namespace e)]
          (not-in-namespace [a b c d e f]))))

*Result:*

    [a b mod1-ns1-c mod1-ns1-d name1-e name1-f e]
    [a b c d e f]
