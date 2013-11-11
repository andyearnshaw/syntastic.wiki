Maintainer:  LCD 47 <lcd047@gmail.com>

__Cppcheck__ is a static analysis tool for C/C++ code.
See [the project's page](http://cppcheck.sourceforge.net/) for details.

## Checker option:
The setting `g:syntastic_cppcheck_config_file` allows you to define
a file that contains additional compiler arguments like include
directories or CFLAGS. If none is given, the filename defaults to
`.syntastic_cppcheck_config`.  This file is expected to contain one
__cppcheck__ option per line.
