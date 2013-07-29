Maintainer:  Recai Oktaş <roktas@bil.omu.edu.tr>

__Rubocop__ is a style checker for Ruby.  See [the project's page](https://github.com/bbatsov/rubocop) for details.

## Notes:
1. Most issues returned by __rubocop__ are warnings, so for best results you should set `g:syntastic_quiet_warnings` to 0 in your vimrc.
2. Only __rubocop__ versions 0.9.0 and later are supported.
3. __Rubocop__ uses locales to figgure out what to do with non-ASCII characters in input files.  On the other hand, syntastic resets locales when running the checkers.  As a work-around, if you need to check files containing non-ASCII characters, you might want to add something like this to your vimrc:
```vim
let g:syntastic_ruby_rubocop_exe = "LC_ALL=en_US.UTF-8 rubocop"
```
Please also note that syntastic can only parse English messages from __rubocop__ regardless of charset, so only English locales are supported.
