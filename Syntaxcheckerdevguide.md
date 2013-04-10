[this is a WIP]


So, you want to write a syntax checker? Read this first.

## Checker directory structure
Checkers go in `syntax_checkers/<filetype>/<checker_name>.vim`

`<checker_name>` can be anything but is usually named after the checker exe.

## Checker anatomy

We will use a (slightly simplified) version of the ruby/mri checker as an example:

    if exists("g:loaded_syntastic_ruby_mri_checker")
        finish
    endif
    let g:loaded_syntastic_ruby_mri_checker=1

    function! SyntaxCheckers_ruby_mri_IsAvailable()
        return executable("ruby")
    endfunction

    function! SyntaxCheckers_ruby_mri_GetHighlightRegex(i)
        if match(a:i['text'], 'assigned but unused variable') > -1
            let term = split(a:i['text'], ' - ')[1]
            return '\V\<'.term.'\>'
        endif

        return ''
    endfunction

    function! SyntaxCheckers_ruby_mri_GetLocList()
        let makeprg = syntastic#makeprg#build({
                    \ 'exe': "ruby",
                    \ 'args': '-w -T1 -c',
                    \ 'subchecker': 'mri' })

        "this is a hack to filter out a repeated useless warning in rspec files
        "containing lines like
        "
        "  foo.should == 'bar'
        "
        "Which always generate the warning below. Note that ruby >= 1.9.3 includes
        "the word "possibly" in the warning
        let errorformat = '%-G%.%#warning: %\(possibly %\)%\?useless use of == in void context,'

        " filter out lines starting with ...
        " long lines are truncated and wrapped in ... %p then returns the wrong
        " column offset
        let errorformat .= '%-G%\%.%\%.%\%.%.%#,'

        let errorformat .= '%-GSyntax OK,' .
                    \ '%E%f:%l: syntax error\, %m,' .
                    \ '%Z%p^,' .
                    \ '%W%f:%l: warning: %m,' .
                    \ '%Z%p^,' .
                    \ '%W%f:%l: %m,' .
                    \ '%-C%.%#'


        return SyntasticMake({ 'makeprg': makeprg, 'errorformat': errorformat })
    endfunction

    call g:SyntasticRegistry.CreateAndRegisterChecker({
        \ 'filetype': 'ruby',
        \ 'name': 'mri'})

Lets go over the parts of this file in detail.

`IsAvailable()`
This callback is used by the core to determine whether the checker should be used. It should check that the checker exe is installed and that any other environment dependencies are met.

In the above example, we simply check that the `ruby` executable is present.

`GetLocList()`
This callback should perform the syntax check and return the results in the form of a vim quickfix list. See `:help getqflist()` for the format.

`GetHighlightRegex(error)`
...

`call g:SyntasticRegistry.CreateAndRegisterChecker({'filetype': 'foo', 'name': 'bar'})`
...

## Helper functions

SyntasticMake

syntastic#makeprg#build


