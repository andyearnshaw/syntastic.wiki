## Maintainers:
* Anthony Carapetis <anthony.carapetis@gmail.com>
* Eric Harmon <http://eharmon.net>

## Checker options:
<dl>
<dt>g:syntastic_perl_interpreter (string; default: 'perl')</dt>
<dd>The perl interpreter to use.</dd>
<dt>g:syntastic_perl_lib_path (string; default: '')</dt>
<dd>Comma-separated list of include directories to be added to the perl command line.</dd>
<dt>g:syntastic_perl_efm_program (string; default: 'efm_perl.pl -c -w')</dt>
<dd>Helper script for munging errors. Any command line parameters should be added here. The program expects a single parameter, the fully qualified filename of the file to be checked. Can be overridden locally to the current buffer by <code>b:syntastic_perl_efm_program</code>.</dd>
</dl>