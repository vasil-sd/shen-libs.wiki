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

## Defining module

### Form: _module_

    (module name dependencies
       Code)

  `name` is a symbol representing the module's name.
  `dependencies` is a list of modules names, enclosed in square brackets as an
ordinary Shen list, representing module dependencies.

  All symbols in a module excluding cases listed below have prefix `name-`,
where `name` is a module name.

* System functions (`define`, `+`, `reverse`, ...) are left untouched.
* Symbols with prefixes `x-` where `x` is listed as a dependency are left
  untouched.

  `module` form is top-level form.

*Example:*

    (module mod-one [mod-zero]
       [a b c mod-zero-a mod-two-b])

*Result:*

    [mod-one-a mod-one-b mod-one-c mod-zero-a mod-one-mod-two-b]

### Form:  _subnamespace_

    (subnamespace prefix exceptions
      Code)

  `prefix` is a symbol, representing namespace within the scope of the form.
`prefix` is attached to symbols within the scope of the form after module name
prefix.
  `exceptions` is a list of symbols, which are not prefixed neither by module
name prefix nor subnamespace prefix.

*Example:*

    (module mod1 []
      (subnamespace ns1 [d]
        [a b c d]))

*Result:*

    [mod1-ns1-a mod1-ns1-b mod1-ns1-c d]

### Form: _namespace-synonyms_

    (namespace-synonyms (name alias
                         name1 alias1 ... )
      Code)

  `name` is a symbol, which represents namespace original name, and `alias` is
a symbol, representing namespace alias. In all symbols, beginning with
`alias-`, `alias-` will be replaced by `name-`.

*Example:*

    (module mod1 []
      (subnamespace ns1 [a b]
        (namespace-synonyms (name1 n1
                             name2 n2)
          [a b c d n1-e n2-f])))

*Result:*

    [a b mod1-ns1-c mod1-ns1-d name1-e name2-f]

### Form: _from-namespace_

    (from-namespace name symbols
      Code)

  `name` is a symbol, which represents namespace name or alias (defined in
upper `namespace-synonym`), and `symbols` is a list of symbols, which will be
prepended by original namespace name.

*Example:*

    (module mod1 []
      (subnamespace ns1 [a b]
        (from-namespace name1 [e f]
          [a b c d e f])))

*Result:*

    [a b mod1-ns1-c mod1-ns1-d name1-e name1-f]


### Form: _not-in-namespace_

    (not-in-namespace
      Code)

  `not-in-namespace` discards all symbols prefixing rules (introduced by upper
module, subnamespace etc, forms) within its scope.

*Example:*

    (module mod1 []
      (subnamespace ns1 [a b]
        (from-namespace name1 [e f]
          [a b c d e f (not-in-namespace e)]
          (not-in-namespace [a b c d e f]))))

*Result:*

    [a b mod1-ns1-c mod1-ns1-d name1-e name1-f e]
    [a b c d e f]

## Module filesystem

  A module `Module` can be simply stored as a single file:

    Module.shen

  If it has multiple files such as language specific files then it is stored
in a directory, where language specific files are named as a `*language*`:

    Module/
      Module.shen
      Scheme.scm
      Common Lisp.lisp

  Similar case with implementation specific files:

    Module/
      Module.shen
      Scheme.scm
      Scheme/
        Gambit.scm
        SCM.scm
      Common Lisp.lisp
      Common Lisp/
        SBCL.lisp
        ECL.lisp

## Using modules

### Setting current module in REPL

    (current-module name [deps])

  Sets current module for interactive development through REPL. If `deps` list
is empty and module `name` is already defined then use its dependencies. If
`deps` list is not empty and module `name` is already defined then redefine
dependencies.

If `name` is `null` then unsets current module.

  Then current module is defined all expressions entered in repl are

### Loading module

    (use-module name1)

  `use-module` loads given module with all its dependencies.

### Installing module

    (install-module "directory-path")

  `install-module` is backend-dependent function which scans directory and
installs a module from given directory including platform-dependent parts.

### Dumping system

    (dump-module-with-deps module lang dir)

  Dumps `module` and its dependencies to language `lang` and save into `dir`
directory. Raises an error if current implementation does not supports `lang`.

### Platform-dependent modules

  Module may optionally contain platform-dependent files. Platform-dependent
files are used instead of common module code on corresponding platforms. It
allows to have platform-optimized version of module functions.

