When building something you should be able to see the product as you work. The basic process while working with components is:

1. Make changes
2. Compile/build
3. Refresh your browser

All you should be doing though is switching between your text editor and your browser. This page serves as a registry for tools which help you achieve this.

* __[jkroso/buildfresh](https://github.com/jkroso/buildfresh)__ - monitors your project and executes a command when files change before refreshing your browser. It should work fine cross platform. Needs to be paired with the [liveReload](http://livereload.com/) browser plugin in order to reload your browser.
* __[sublime-component](https://gist.github.com/4700806)__ - a tiny plugin for [st3](http://www.sublimetext.com/). runs `make` on `post_save`.