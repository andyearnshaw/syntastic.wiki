Maintainer:  Eivind Uggedal <eivind@uggedal.com>

__puppet-lint__ is a style checker for [puppet](http://projects.puppetlabs.com/projects/puppet) manifests.
See [the project's page](http://puppet-lint.com/) for details.

It requires [puppet](http://projects.puppetlabs.com/projects/puppet) to be installed in order to produce meaningful results.

## Note:
__Puppet__ uses locales to figgure out what to do with non-ASCII characters in manifest files.  On the other hand, syntastic resets locales when running the checkers.  As a work-around, if you need to check manifests containing non-ASCII characters, you might want to add something like this to your vimrc:
```vim
let g:syntastic_puppet_puppet_exe = "LC_ALL=en_US.UTF-8 puppet"
let g:syntastic_puppet_puppetlint_exe = "LC_ALL=en_US.UTF-8 puppet-lint"
```

Please also note that syntastic can only parse English messages from __puppet__ regardless of charset, so only English locales are supported.
