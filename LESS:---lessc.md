Maintainer:  Julien Blanchard <julien@sideburns.eu>

__lessc__ is a compiler for LESS.  See [the project's page][0] for
details.

## Checker options:

To send additional options to less use the variable `g:syntastic_less_options`.
The default is
```vim
let g:syntastic_less_options = "--no-color"
```
To use `less-lint` instead of `less` set the variable
`g:syntastic_less_use_less_lint`.

[0]: http://lesscss.org/
