Maintainer:  Lincoln Stoll <l@lds.li>

## Checker options:
Specify additional options to __coffeelint__ with `g:syntastic_coffee_coffeelint_args`. E.g. to specify a config file:

    let g:syntastic_coffee_coffeelint_args = "--csv --file config.json"

*Note*: [You must preserve the `--csv` option](https://github.com/scrooloose/syntastic/issues/694) otherwise syntastic cannot read coffeelint's output format