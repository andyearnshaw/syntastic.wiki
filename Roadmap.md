This is a WIP and is more of an ideas vomit at the moment.

## Async updating ##

There has been a lot of interest in this and at least 2 pull requests with proofs of concept.

We should move the error updating code out into a class, then we will be able to swap this out for an async class with the same interface.

## Create error notifier classes ##

Syntastic has about 6 ways to notify the user of errors (signs, location list, highlighting, balloons, ...).

There should be a separate class for each of these methods that conforms to an interface so we can do something like:

    for notifier in g:syntastic_enabled_notifiers
        call notifier.notify(loclist, bufnr)
    endfor

Then, if people want to write their own notifiers, they can.

Note that the bufnr arg will be required for async.

## Start making releases again ##

The last official release (2.3.0) was over a year ago. Since then syntastic has changed pretty drastically. The next release should be 3.0.0.

## Doc updates for checker devs ##

Write a wiki page guide for people that want to write a checker. Cover things like:

* `SyntasticMake`
* `syntasitc#makeprg#build`
* The functions that make up a syntax checker (`Syntasitc_ft_(IsAvailable|GetHighlightRegex|GetLocList)` ) and the naming conventions.
* The directory structure of the checkers
* ...

Basically anything a new developer would need to write a checker.


## Contributor guidelines ##

Need a doc for this.


## Add a debug flag ##

Users should be able to do something like `:let g:syntastic_debug` and see debugging info about what makeprg and checkers etc syntastic is using. This will be useful for users in situtations like in @508 where they cant tell if their makeprg#build settings are getting used.