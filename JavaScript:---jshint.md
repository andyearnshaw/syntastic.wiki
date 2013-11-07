Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

__JSHint__ is a tool to detect errors and potential problems in
JavaScript files.  See [the project's page][0] for
details.

## Note:
If you're checking files containing tab characters then __JSHint__'s
idea of tabstop must match Vim's `tabstop`, otherwise syntastic will
highlight the errors at shifted positions.  By default __JSHint__'s
tabstop is 4, while Vim's default `tabstop` is 8.

In order to change __JSHint__'s tabstop you have to change its
[indent][1] config option.  One way to do that is to put it in a file
named `.jshintrc` in the current dirrectory, the parent directories, or
your home directory.  The file is supposed to be in JSON format.  For
example:
```json
{
    "indent": 8
}
```
See [JSHint documentation][2] for more details.

Please note however that setting [indent][1] also triggers the
indentation checksi in __JSHint__.  If that is undesirable, your only
other option is to leave __JSHint__'s tabstop alone, and change Vim's
`tabstop` to 4.  To change Vim's `tabstop`, you can add this to your
`vimrc`:
```vim
set tabstop = 4
```

[0]: http://jshint.com/
[1]: http://jshint.com/docs/options/#indent
[2]: http://jshint.com/docs/
