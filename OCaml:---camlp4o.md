Maintainer:  Török Edwin <edwintorok@gmail.com>

__ocamlc__ is a compiler for Caml.  See [the project's page][0] for
details.

## Checker options:

The more reliable way to check for a single .ml file is to use __ocamlc__.
You can do that setting this in your .vimrc:
```vim
let g:syntastic_ocaml_use_ocamlc = 1
```
It's possible to use __ocamlc__ in conjuction with Jane Street's __core__. In order
to do that, you have to specify something like this in your .vimrc:
```vim
let g:syntastic_ocaml_use_janestreet_core = 1
let g:syntastic_ocaml_janestreet_core_dir = '/path/to/core/dir'
```
Where path is the path to your core installation (usually a collection
of .cmx and .cmxa files).

By default the __camlp4o__ preprocessor is used to check the syntax of .ml, and .mli files,
__ocamllex__ is used to check .mll files and __menhir__ is used to check .mly files.
The output is all redirected to `/dev/null`, nothing is written to the disk.

If your source code needs __camlp4r__ then you can define this in your .vimrc:
```vim
let g:syntastic_ocaml_camlp4r = 1
```
If you used some syntax extensions, or you want to also typecheck the source
code, then you can define this:
```vim
let g:syntastic_ocaml_use_ocamlbuild = 1
```
This will run `ocamlbuild <name>.inferred.mli`, so it will write to your \_build
directory (and possibly rebuild your `myocamlbuild.ml` plugin), only enable this
if you are ok with that.

If you are using syntax extensions / external libraries and have a properly
set up \_tags (and `myocamlbuild.ml` file) then it should just work
to enable this flag and get syntax / type checks through syntastic.

For best results your current directory should be the project root
(same situation if you want useful output from `:make`).

[0]: http://caml.inria.fr/
