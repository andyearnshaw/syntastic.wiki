Maintainer:  Eivind Uggedal <eivind@uggedal.com>

__Puppet__ is an automated administrative engine for UNIX systems.
See [the project's page](http://projects.puppetlabs.com/projects/puppet) for details.

## Note:
__Puppet__ uses locales to figgure out what to do with non-ASCII characters in manifest files.  On the other hand, syntastic resets locales when running the checkers.  As a work-around, if you need to check manifests containing non-ASCII characters, you might want to add something like this to your vimrc:
```vim
let g:syntastic_puppet_puppet_exe = "LC_ALL=en_US.UTF-8 puppet"
```
A similar work-around is needed for __puppet-lint__.

Please also note that syntastic can only parse English messages from __puppet__ regardless of charset, so only English locales are supported.