## Maintainers:
* Anthony Carapetis <anthony.carapetis@gmail.com>
* Eric Harmon <http://eharmon.net>

## Checker options:
<dl>
<dt>g:syntastic_perl_interpreter (string; default: 'perl')</dt>
<dd>The perl interpreter to use.</dd>
<dt>g:syntastic_perl_lib_path (list; default: [])</dt>
<dd>List of include directories to be added to the perl command line.  Example:</dd>
</dl>
```vim
let g:syntastic_perl_lib_path = [ './lib', './lib/auto' ]
```