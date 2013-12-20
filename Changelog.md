## Development version

### Core changes:
* Overhaul of the checker infrastructure (@lcd047)
* More detailed debugging (@lcd047)
* New command `:SyntasticSetLoclist` (@lcd047)
* `:SyntasticCheck` now accepts multiple parameters (@lcd047)
* `:SyntasticInfo` now takes an optional argument (@lcd047)
* Various bugs have been fixed.

### Syntax checker changes:
* Added [[cppcheck|C++:---cppcheck]] checker for C/C++ (@lcd047)
* Added [[eslint|JavaScript:---eslint]] checker for JavaScript (@maksimr)
* Added [[yamlxs|YAML:---yamlxs]] checker for YAML (@colinmkeith)
* Added [[msgfmt|PO:---msgfmt]] checker for .po files (@syucream)
* Added [[limbo|Limbo:---limbo]] checker for Limbo (@powerman)
* Added [[racket|Racket:---racket]] checker for Racket (@2sb18)
* Added [[flex|Lex:---flex]] checker for Lex (@lcd047)
* Added [[bison|YACC:---bison]] checker for YACC (@lcd047)
* Various bugs have been fixed.

## 3.2.0:

### Core changes:
* Allow `g:syntastic_filetype_map` to apply to composite filetypes (@lcd047)
* Re-read `g:syntastic_mode_map` at each attempted check (@lcd047)
* New config variable `g:syntastic_delayed_redraws` (@lcd047)
* New config variable `g:syntastic_id_checkers` (@lcd047)
* Various bugs have been fixed.

### Syntax checker changes:
* Added [[swiffer|Dust:---swiffer]] checker for Dust.js (@smfoote)
* Rework of the `gcc` checkers (@lcd047)
* Rework of the [[perl|Perl:---perl]] checker (@lcd047)
* Added [[handlebars|Handlebars:---handlebars]] checker for Handlebars (@mutewinter)
* Added [[foodcritic|Chef:---foodcritic]] checker for Chef (@dougireton)
* Added [[rubylint|Ruby:---rubylint]] checker for Ruby (@YorickPeterse)
* Added [[shellcheck|Sh:---shellcheck]] checker for sh (@lcd047)
* Added [[scss_lint|SCSS:---scss_lint]] checker for SCSS (@sds)
* Various bugs have been fixed.

## 3.1.0

### Core changes:
* Added simple debug message system `:let g:syntastic_debug=1` to activate (@scrooloose)
* Added `:SyntasticInfo` command (@scrooloose)
* Refactor notifier mechanisms into notifier classes (@lcd047)
* Syntastic no longer calls `:quit` (@kovidgoyal)
* New option `g:syntastic_check_on_wq` (@lcd047)
* New option `g:syntastic_ignore_files` (@lcd047)
* New option `g:syntastic_filetype_map` (@lcd047)
* New command `:SyntasticReset` (@lcd047)
* New option `g:syntastic_aggregate_errors` (@lcd047)
* Many optimisations and speed improvements (@lcd047)
* Many bugs fixed.

### Syntax checker changes:
* Added [[govet|Go:---govet]] for google go (@kisielk)
* Rework of [[w3|HTML:---w3]] (@lcd047)
* Added [[py3kwarn|Python:---py3kwarn]] for Python 3 (@liamcurry)
* Added [[rubocop|Ruby:---rubocop]] checker for ruby (@roktas)
* Added [[splint|C:---splint]] checker for C (@lcd047)
* Added [[llvm|LLVM:---llvm]]  checker (@superjoe30)
* Added [[pep8|Python:---pep8]] checker for Python (@lcd047)
* Added [[mandoc|nroff:---mandoc]] checker for nroff (@lcd047)
* Added [[podchecker|POD:---podchecker]] checker for POD (@lcd047)
* Added [[oclint|C:---oclint]] checker for C, C++, and Objective-C (@unc0)
* Added [[atdtool|Text:---atdtool]] spelling, style, and grammar checker (@lcd047)
* Added checkers for Objective-C++
* Added [[golint|Go:---golint]] checker for Go (@hirochachacha)
* Added [[cobc|COBOL:---cobc]] checker for COBOL (@lcd047)
* Split [[puppetlint|Puppet:---puppetlint]] into separate checkers [[puppet|Puppet:---puppet]] and [[puppetlint|Puppet:---puppetlint]] (@lcd047)
* Made the [[haxe|Haxe:---haxe]] checker aware of [Vaxe](https://github.com/jdonaldson/vaxe) (@jdonaldson)
* Improved maven management for the [[javac|Java:---javac]] checher (@jvenant)
* Improved working with mix projects for [[elixir|Elixir:---elixir]] (@thomas-holmes)
* Added [[hss|HSS:---hss]] checker for [HSS](http://ncannasse.fr/projects/hss) (@jdonaldson)
* Added [[pylama|Python:---pylama]] checker for Python (@lcd047)
* Added [[fsc|Scala:---fsc]] checker for Scala (@kongo2002)
* New options `g:syntastic_html_tidy_blocklevel_tags`, `g:syntastic_html_tidy_inline_tags`, and `g:syntastic_html_tidy_empty_tags` for the [[tidy|HTML:---tidy]] checker (@anshul)
* The __gentoo-metadata__ filetype is now an alias to __xml__; the [[docs|Gentoo---Metadata:---xmllint]] still apply (@lcd047)
* Split [[ghc-mod|Haskell:---ghc-mod]] into separate checkers [[ghc-mod|Haskell:---ghc-mod]] and [[hlint|Haskell:---hlint]] (@zenzike)
* Added [[verilator|Verilog:---verilator]] checker for Verilog (@Kocha)
* Added [[asciidoc|AsciiDoc:---asciidoc]] checker for AsciiDoc (@lcd047)
* Added [[pep257|Python:---pep257]] checker for Python docstrings (@marc2982)
* Many bugs fixed.

## 3.0.0

There have been almost 570 commits since version 2.3.0 so the changes are simply too many to list individually. Some highlights:

### Core changes:
* Massively refactor the core code and the interface to the checkers. Checkers are now objects in the core and many can be loaded per filetype simultaneously.
* Allow checkers to be chained together - see `:help syntastic-checker-options.`
* Add a param to `:SyntasticCheck` to allow a specific checker to be called.
* Don't clobber the location list by default - see `:help syntastic_always_populate_loc_list` to override this.
* Allow the error signs to be customised - see `:help syntastic_error_symbol`.

### Syntax checker changes:

* Many new and updated checkers.
* Refactor most checkers to use a new system of makeprg generation. This allows users to override parts of the syntax checker shell command easily. See `:help syntastic-config-makeprg`.
