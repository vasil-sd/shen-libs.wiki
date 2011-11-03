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

## Implementation

Implementation of module system is complete and its sources will be available
after testing.

## Defining module

A module consists of *manifest* file and source files. A *manifest* file is an
ordinary Shen source which contains *single* definition `register-module`.

### Module's manifest

    (register-module
     [ [name: Module-A]
       [author: "Mr. R"]
       [license: "Public domain"]
       [version: "1.2"]
       [desc: "Module for performing YYY"]
       [depends: Module-B Module-C]
       [load: "module-a-src.shen"
              "module-a-src2.shen"]
       [dump: "module-a-src.shen"
              "module-a-src2.shen"] ] )

Where required fields are either `name` and `load` or `name`, `load-fn`,
`dump` (or `dump-fn`).

*name*: _(symbol)_ a name of a module.

*author*: _(string)_ an author of a module. Not used by module system itself.

*license*: _(string)_ a license of a module. Not used by module system itself.

*version*: _(string)_ a version of a module. Not used by module system itself.

*desc*: _(string)_ a short description of a module. Not used by module system
itself.

*depends*: _(list symbol)_ dependencies of a module.

*load*: _(list string)_ a list of module sources to load. A files' path is
relative to a directory with manifest.

*dump*: _(list string)_ a list of module sources to dump. If not defined then
equals to files defined in `load` directive.

*load-fn*: _(symbol)_ a name of function to use for loading a module instead
of list defined in `load` directive. A function should be defined in this
manifest file. If `load-fn` is defined then `load` field is ignored.

*unload-fn*: _(symbol)_ a name of function what is called before module is
reloaded .

*dump-fn*: _(symbol)_ a name of function to use for dumping a module instead
of list defined in *dump* directive. A function should be defined in this
manifest file. If `dump-fn` is defined then `dump` field is ignored.

  Functions in `load-fn` and `unload-fn` take a module's path as first
argument and have the type: (string --> boolean).

  Function in `dump-fn` takes _target language_, _target implementation_,
_target directory_ as arguments and has the type: (symbol --> symbol --> string --> boolean).

## Module filesystem

  A module `Module` is stored in a directory `Module`. That directory is
searched in directories defined in `*modules-paths*` list. A module's manifest
is named `module.shen`.

    Mod-X/
      module.shen
      mod-x.shen
      cl.lisp
      cl-sbcl.lisp
      ...
      scheme.scm
      scheme/
        gambit.scm
        chibi.scm

## Using modules

### Setting current module in REPL

    (current-namespace Ns)
    (current-namespace Ns Exception-prefixes)

  Both forms set current namespace for interactive development through REPL.
Second form redefines exception prefixes of a namespace `Ns` to
`Exception-prefixes`.

  If `name` is `null` then current namespace unset.

  When current namespace is defined all expressions entered in repl are
interpreted as if they are placed inside `(namespace ...) special form.

### Loading module

    (use-modules Modules)

  *type*: ((list symbol) --> boolean)

  `use-modules` loads given modules with all theirs dependencies. Any module
already loaded won't be loaded twice. Use `reload-module` to reload modules.

### Dumping system

    (dump-module Module Lang Impl Dir)

  *type*: symbol --> symbol --> symbol --> string --> boolean

  Dumps `Module` and its dependencies to implementation `Impl` of language
`Lang` and save into `Dir` directory. Raises an error if current
implementation does not supports either `Impl` or `Lang`.

### Reloading module

Sometimes it is required to reload a new version of module but `use-module`
doesn't reload modules.

    (reload-module Module)

  *type*: symbol --> boolean

  Reloads a module `Module`.

### Query modules

    (list-modules all)
    (list-modules loaded)

  *type*: symbol --> (list symbols)

  Shows a list of known or loaded modules.

### Platform-dependent modules

  Module may optionally contain platform-dependent files. Platform-dependent
files are used instead of common module code on corresponding platforms. It
allows to have platform-optimized version of module functions.
