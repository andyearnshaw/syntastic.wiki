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

        let errorformat  = ',%-GSyntax OK,%E%f:%l: syntax error\, %m'
        let errorformat .= ',%Z%p^,%W%f:%l: warning: %m,%Z%p^,%W%f:%l: %m,%-C%.%#'
        return SyntasticMake({ 'makeprg': makeprg, 'errorformat': errorformat })
    endfunction

    call g:SyntasticRegistry.CreateAndRegisterChecker({
        \ 'filetype': 'ruby',
        \ 'name': 'mri'})

Lets go over the parts of this file in detail.

`IsAvailable()`
...

`GetLocList()`
...

`GetHighlightRegex(error)`
...

`call g:SyntasticRegistry.CreateAndRegisterChecker({'filetype': 'foo', 'name': 'bar'})`
...

## Helper functions

SyntasticMake

syntastic#makeprg#build


