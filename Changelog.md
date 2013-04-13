## 3.0.0

Core changes:

* allow checkers to be chained together - see :help syntastic-checker-options
* add a param to `:SyntasticCheck` to allow a specific checker to be called
* don't clobber the location list by default - see :help syntastic_always_populate_loc_list to override this
* allow the error signs to be customised - see :help syntastic_error_symbol
* massively refactor the core code and the interface to the checkers

Syntax checker changes:

* many new and updated checkers
* refactor most checkers to use a new system of makeprg generation. This allows users to override parts of the syntax checker shell command easily. See :help syntastic-config-makeprg
