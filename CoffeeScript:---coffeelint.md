Maintainer:  Lincoln Stoll <l@lds.li>

## Checker options:
Specify additional options to __coffeelint__ with `g:syntastic_coffee_coffeelint_args`. E.g. to specify a config file:
```vim
let g:syntastic_coffee_coffeelint_args = "--csv --file config.json"
```
## Note:
You must [preserve the `--csv` option][0] otherwise syntastic cannot read coffeelint's output format.

[0]: https://github.com/scrooloose/syntastic/issues/694

