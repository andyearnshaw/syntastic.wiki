Maintainer:  Anthony Carapetis <anthony.carapetis@gmail.com>

__ghc-mod__ is a backend command to enrich Haskell programming on
editors including Emacs, Vim, and Sublime.  See [the project's page][0]
for more information.

## Note:
If you work with `.hsc` files you might consider using [this wrapper][1]
for __ghc-mod__.  Just install it in your $PATH and point syntastic to
it:
```vim
let g:syntastic_haskell_ghc_mod_exec = 'ghc-mod.sh'
```

[0]: http://www.mew.org/~kazu/proj/ghc-mod/en/
[1]: https://gist.github.com/lcd047/7796203
