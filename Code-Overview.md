Note: This is the first attempt at organizing into modules and I'm not entirely happy with the approach. Also, the code is verbose for the purposes of clarity and learning. But, the redundant and single-use functions will be refactored out.

Credit: The initial pass at this is highly based upon the work of [Peter Michaux](http://peter.michaux.ca/). My major changes are noted in the README.md and ptscheme.c files.

## Major code components

* **environments** - Provides functions supporting the list s-expression environments and variable storage. '_init_environment()_' gets everything going by creating an empty environment and global environment singletons. '_setup_enviornment()_' populates a new environment with the primitive procedures. '_define_variable()_', '_set_variable_value()_', and '_lookup_variable_value()_' provide neutered CRUD (no delete) operations on environment variables.  The remaining functions are helpers.
* **hashtable** - Provides functions to add symbols to, and retrieve them from, a hash table.
* **lispbool**, **lispchar**, **lispint**, **lispfloat**, and **lispstr** - Provide a factory function and testors for the booleans, characters, integers, real numbers, and strings respectively.
* **lisperr** - Provides an error object type used by the basic error control approach currently implemented.
* **lisppair** - Provides functions to build list pairs and return their parts.
* **memmanager** - Provides memory management functions which, at the current time, are none other than grabbing more space. Also, allocating space for strings is spread through the code and needs to be consolidated into this module too.  Eventually, functions will be expanded out to provide garbage collection.
* **primitives** - Provides functions to support the implementation of the currently supported primitives. Also, '_populate_environment()_' populates these primitives into a passed environment. There is a lot of redundancy and verbosity in here that will be cleaned up.
* **symbols** - Provides singleton factories for all the primitive symbols currently supported. The redundancy in here needs to be removed too.
* **replread**, **repleval**, **replprint** -
  * **replread** - provides a basic hand-coded recursive descent parser and helper functions. Grown organically, I'm sure it can be optimized
  * **repleval** - implements the native C-based eval engine pattered after the meta-evaluator in [SICP](https://mitpress.mit.edu/sicp/). Tons of credit goes to [Peter Michaux](http://peter.michaux.ca/) for his work in pulling this together.
  * **replprint** - a basic recursive print capability used to complete the REPL loop
* **ptscheme** - the _main()_ which sets up the initial environment and implements the REPL itself.  Also, ptscheme.h provides the definition for the object structure used through the implementation
