Maintainer:  LCD 47 <lcd047@gmail.com>

You can instruct Syntastic to use the [online service](http://validator.nu/), or you can install the checker from [sources](http://about.validator.nu/#src), and tell Syntastic to use the local validator.  See [the project's page](http://about.validator.nu/) for more details about __validator__.

Checker options:
----------------

<dl>
<dt>g:syntastic_html_validator_api (string; default: 'http://validator.nu/')</dt>
<DD>url OF THe service to use for checking; leave it to the default to run the checks against http://validator.nu/, or set it to 'http://localhost:8888/' if you're running a local service as per [the official docs](http://about.validator.nu/#src)</dd>
<dt>g:syntastic_html_validator_parser (string; default: empty)</dt>
<dd>parser to use; legal values are: `xml`, `xmldtd`, `html`, `html5`, `html4`, `html4tr`; set it to `html5` to check HTML5 files;  see [the wiki](http://wiki.whatwg.org/wiki/Validator.nu_Common_Input_Parameters#parser) for reference</dd>
<dt>g:syntastic_html_validator_nsfilter (string; default: empty)</dt>
<dd>sets the nsfilter for the parser; see [the wiki](http://wiki.whatwg.org/wiki/Validator.nu_Common_Input_Parameters#nsfilter) for details</dd>
</dl>
