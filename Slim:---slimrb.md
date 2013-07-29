Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

__Slimrb__ is a processor for the template language __Slim__.
See [the project's page](https://github.com/slim-template/slim) for details.

## Note:
__Slimrb__ uses locales to figgure out what to do with non-ASCII characters in input files.  On the other hand, syntastic resets locales when running the checkers.  As a work-around, if you need to check files containing non-ASCII characters, you might want to add something like this to your vimrc:
```vim
let g:syntastic_slim_slimrb_exe = "LC_ALL=en_US.UTF-8 slimrb"
```
Please also note that syntastic can only parse English messages from __slimrb__ regardless of charset, so only English locales are supported.
