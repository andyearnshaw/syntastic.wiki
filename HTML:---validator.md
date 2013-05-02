Maintainer:  LCD 47 <lcd047@gmail.com>

You can instruct Syntastic to use the [online service](http://validator.nu/), or you can install the checker from [sources](http://about.validator.nu/#src), and tell Syntastic to use the local validator.  See [the project's page](http://about.validator.nu/) for more details about __validator__.

## Checker options:
<dl>
<dt>g:syntastic_html_validator_api (string; default: 'http://validator.nu/')</dt>
<DD>URL of the service to use for checking; leave it to the default to run the checks against <code>http://validator.nu/</code>, or set it to <code>http://localhost:8888/</code> if you're running a local service as per the <a href="http://about.validator.nu/#src">official docs</a></dd>
<dt>g:syntastic_html_validator_parser (string; default: empty)</dt>
<dd>parser to use; legal values are: <code>xml</code>, <code>xmldtd</code>, <code>html</code>, <code>html5</code>, <code>html4</code>, <code>html4tr</code>; set it to <code>html5</code> to check HTML5 files;  see the <a href="http://wiki.whatwg.org/wiki/Validator.nu_Common_Input_Parameters#parser">wiki</a> for reference</dd>
<dt>g:syntastic_html_validator_nsfilter (string; default: empty)</dt>
<dd>sets the <code>nsfilter</code> for the parser; see the <a href="http://wiki.whatwg.org/wiki/Validator.nu_Common_Input_Parameters#nsfilter">wiki</a> for details</dd>
</dl>