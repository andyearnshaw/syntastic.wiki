Maintainer:  LCD 47 <lcd047@gmail.com>

This is a syntax checker for YAML 1.1 using the Perl module [`YAML::XS`](https://metacpan.org/pod/YAML::XS).

## Checker options:
<dl>
<dt>g:syntastic_perl_interpreter (string; default: 'perl')</dt>
<dd>The perl interpreter to use.</dd>
<dt>g:syntastic_perl_lib_path (list; default: [])</dt>
<dd>List of include directories to be added to the perl command line.  Example:</dd>
</dl>
```vim
let g:syntastic_perl_lib_path = [ '/usr/local/lib/perl5/auto' ]
```
