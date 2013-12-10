Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

To activate the checker, set the following:
```vim
let g:syntastic_html_checkers = ['w3']
```
## Checker options:
<dl>
<dt>g:syntastic_html_w3_api (string; default: 'http://validator.w3.org/check')</dt>
<dd>URL of the service to use for checking; leave it to the default to run the checks against <code>http://validator.w3.org/</code>, or set it to <code>http://localhost/w3c-validator/check</code> if you're running a local service</dd>
</dl>
