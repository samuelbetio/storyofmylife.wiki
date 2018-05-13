When building something you should be able to see the product as you work, and while component does require a build step it's simple to make process transparent. The following are some tools to help you achieve this:

* __[jkroso/buildfresh](https://github.com/jkroso/buildfresh)__ - monitors your project and executes a command when files change before refreshing your browser. It should work fine cross platform. Needs to be paired with the [liveReload](http://livereload.com/) browser plugin in order to reload your browser.
* __[sublime-component](https://gist.github.com/4700806)__ - a tiny plugin for [st3](http://www.sublimetext.com/). runs `make` on `post_save`.
* __[watch](https://github.com/visionmedia/watch)__ - periodically execute a command
* __[sublime-reload](https://github.com/yields/st3-refresh-on-save)__ - reloads all styles on sublime post save, this works on safari, chrome and chrome canary. works only on macs.
* __[calce/packrat](https://github.com/calce/packrat)__ - Watch and rebuild components, live css update on css file changes or reload page on js file changes.
* __[jprichardson/tin](https://github.com/jprichardson/tin)__ - Easily manage NPM, component, and bower package files so that your components can be used with other JavaScript dependency managers and module loaders.