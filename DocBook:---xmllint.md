Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

__xmllint__ is a checker and transformer tool for XML files, distributed
with the [libxml][0] package.  See the tool's [manual][1] for more
information.

## Note:

You can use a local installation of DTDs to significantly speed up
validation and allow you to validate XML data without network access,
see the [xmlcatalog manual][2] and the [catalog documentation][3] for
more information.

For an example of a DTD catalog see f.i. [XMLCatalog][4].  In order
to use it with syntastic you have to clone it to a local directory,
and point the environment variable `XML_CATALOG_FILES` to the file
`catalog.xml` in the said directory:

```sh
XML_CATALOG_FILES=/some/path/XMLCatalog/catalog.xml
export XML_CATALOG_FILES
```

Otherwise XML catalogs located in `/etc/xml/catalog` are used by
default.

[0]: http://www.xmlsoft.org/
[1]: http://xmlsoft.org/xmllint.html
[2]: http://www.xmlsoft.org/xmlcatalog_man.html
[3]: http://www.xmlsoft.org/catalog.html
[4]: https://github.com/darcyparker/XMLCatalog
