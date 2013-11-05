Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

See the [HTML Tidy Library Project page][0] for more information about `tidy` and installation instructions.

## Checker options:
<dl>
<dt>g:syntastic_html_tidy_ignore_errors (list; default: [])</dt>
<dd>list of errors to ignore</dd>
<dt>g:syntastic_html_tidy_blocklevel_tags (list; default: [])</dt>
<dd>list of additional blocklevel tags, to be added to <code><a href="http://tidy.sourceforge.net/docs/quickref.html#new-blocklevel-tags">--new-blocklevel-tags</a></code></dd>
<dt>g:syntastic_html_tidy_inline_tags (list; default: [])</dt>
<dd>list of additional inline tags, to be added to <code><a href="http://tidy.sourceforge.net/docs/quickref.html#new-inline-tags">--new-inline-tags</a></code></dd>
<dt>g:syntastic_html_tidy_empty_tags (list; default: [])</dt>
<dd>list of additional empty tags, to be added to <code><a href="http://tidy.sourceforge.net/docs/quickref.html#new-empty-tags">--new-empty-tags</a></code></dd>
</dl>

## Example:
If __tidy__ produces the error `<input> proprietary attribute "role"`
and you want to ignore all errors of this specific type, add something
like this to your vimrc:
```vim
let g:syntastic_html_tidy_ignore_errors = [ '<input> proprietary attribute "role"' ]
```
The patterns in `g:syntastic_html_tidy_ignore_errors` are
case-sensitive, and are matched as substrings (not regular expressions)
against the error messages.

[0]: http://tidy.sourceforge.net/
