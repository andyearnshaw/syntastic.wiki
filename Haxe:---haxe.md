Maintainer:  David Bernard <david.bernard.31@gmail.com>

__Haxe__ is a programming language and compiler that can produce applications and source code for multiple different platforms from a single code-base.  See the [project's page](http://haxe.org/) for details.

## Checker options:
By default the checker will search parent folders for `hxml` files, and use the first one it finds.
You can override that behaviour by pointing `g:vaxe_hxml` or `b:vaxe_hxml` to a specific build file.
Those variables can also be set by [Vaxe](https://github.com/jdonaldson/vaxe).