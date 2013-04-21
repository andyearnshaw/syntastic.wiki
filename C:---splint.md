Maintainer:  LCD 47 <lcd047@gmail.com>

__Splint__ is a tool for statically checking C programs for security vulnerabilities, see
[the official page](http://www.splint.org/) for details.

Checker options:
----------------
The setting `g:syntastic_splint_config_file` allows you to define a file
that contains additional compiler arguments like include directories or
CFLAGS. If none is given the filename defaults to `.syntastic_splint_config`.
This file is expected to contain one __splint__ option per line.
