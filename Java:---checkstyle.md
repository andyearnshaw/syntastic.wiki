Maintainer:  Dmitry Geurkov <d.geurkov@gmail.com>

__Checkstyle__ is a style checker for Java.
See [the project's page](http://checkstyle.sourceforge.net/) for details.

## Checker options:
<dl>
<dt>g:syntastic_java_checkstyle_classpath (string; default: `checkstyle-5.5-all.jar`)</dt>
<dd>path to <code>checkstyle-*-all.jar</code></dd>
<dt>g:syntastic_java_checkstyle_conf_file (string; default: `sun_checks.xml`)</dt>
<dd>path to the configuration file to use.</dd>
</dl>

## Note:
The checker was tested with __checkstyle__ version 5.5.
If you're using it with version 5.6 you should
[remove DoubleCheckedLocking](http://stackoverflow.com/a/12798807/1658042)
from your configuration file.
