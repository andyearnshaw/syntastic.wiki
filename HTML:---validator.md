Maintainer:  LCD 47 <lcd047@gmail.com>

For details about validator see: http://about.validator.nu/

Checker options:
----------------

<dl>
<dt>g:syntastic_html_validator_api (string; default: 'http://validator.nu/')</dt>
<dd>URL of the service to use for checking; leave it to the default to run the checks against http://validator.nu/, or set it to 'http://localhost:8888/' if you're running a local service as per http://about.validator.nu/#src</dd>
<dt>g:syntastic_html_validator_parser (string; default: empty)</dt>
<dd>parser to use; legal values are: xml, xmldtd, html, html5, html4, html4tr; set it to 'html5' to check HTML5 files;  see the wiki for reference: http://wiki.whatwg.org/wiki/Validator.nu_Common_Input_Parameters#parser</dd>
<dt>g:syntastic_html_validator_nsfilter (string; default: empty)</dt>
<dd>sets the nsfilter for the parser; see the wiki for details: http://wiki.whatwg.org/wiki/Validator.nu_Common_Input_Parameters#nsfilter</dd>
</dl>
