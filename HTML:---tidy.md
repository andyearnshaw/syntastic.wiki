Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

See the [HTML Tidy Library Project page][0] for more information about `tidy` and installation instructions.

## Checker options:
<dl>
<dt>g:syntastic_html_tidy_ignore_errors (list; default: [])</dt>
<dd>
list of errors to ignore

<p>
If you are getting the error <code>&lt;input> proprietary attribute "role"</code>, and you want to ignore all future errors of this specific type, set the following in your vimrc (or ~/.vim/ftplugin/html.vim)
</p>
<pre><code>let g:syntastic_html_tidy_ignore_errors = [
  \ "&lt;input> proprietary attribute \"role\"",
\]</pre></code>
<p>
If you want to ignore all future errors of pertaining to the role attribute for all element types, then remove the specific element type from your entry.  There errors are not matched exactly, but through inclusiveness.
</p>
<pre><code>let g:syntastic_html_tidy_ignore_errors = [
  \ "proprietary attribute \"role\"",
\]</pre></code>
</dd>
<dt>g:syntastic_html_tidy_blocklevel_tags (list; default: [])</dt>
<dd>list of additional blocklevel tags, to be added to <code><a href="http://tidy.sourceforge.net/docs/quickref.html#new-blocklevel-tags">--new-blocklevel-tags</a></code></dd>
<dt>g:syntastic_html_tidy_inline_tags (list; default: [])</dt>
<dd>list of additional inline tags, to be added to <code><a href="http://tidy.sourceforge.net/docs/quickref.html#new-inline-tags">--new-inline-tags</a></code></dd>
<dt>g:syntastic_html_tidy_empty_tags (list; default: [])</dt>
<dd>list of additional empty tags, to be added to <code><a href="http://tidy.sourceforge.net/docs/quickref.html#new-empty-tags">--new-empty-tags</a></code></dd>
</dl>

 [0]: http://tidy.sourceforge.net/