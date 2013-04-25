Maintainer:  Brandon Thomson <bt@brandonthomson.com>

This syntax checker does not reformat your source code.
Use a `BufWritePre` autocommand towards that end:

    autocmd FileType go autocmd BufWritePre <buffer> Fmt
