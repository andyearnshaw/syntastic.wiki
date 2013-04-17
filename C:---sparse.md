Maintainer:  Daniel Walker <dwalker@fifo99.com>

The setting `g:syntastic_sparse_config_file` allows you to define a file
that contains additional compiler arguments like include directories or
CFLAGS. The file is expected to contain one option per line. If none is
given the filename defaults to `.syntastic_sparse_config`:

    let g:syntastic_sparse_config_file = '.config'

