## Adding to this page

When you add a component to this page, have a look at how others have done so, it should be a single item, with a link to the project's source code, and a short description (one line after formatting has been applied).

If you see a component without a description, feel free to edit the page and add it in, any contributions are appreciated.

# Table of contents

* [Frameworks](#frameworks)
* [AJAX](#ajax)
* [Routing](#routing)
* [UI Elements](#ui)
* [DOM Manipulation](#dom-manipulation)
* [Control Flow](#control-flow)
* [Utilities](#utilities)
* [Other](#other)

<a name="wiki-components"></a>
# [Components](#components)

<a name="wiki-frameworks"></a>
## [Frameworks](#frameworks)

**Please don't depend on these when writing public components, but you may want to when writing an application. The eventual goal of components is that you use only the pieces that you need, not large libraries like jQuery. However if you must use them for now, design your APIs in such a way that these are merely implementation details.**

* [component/underscore](https://github.com/component/underscore) — Helpers for writing functional JavaScript
* [component/jquery](https://github.com/component/jquery) — Provides methods for a huge variety of tasks from DOM manipulation to AJAX
* [component/zepto](https://github.com/component/zepto) — Smaller faster jQuery without compatibility with older browsers

<a name="wiki-ajax"></a>
## [AJAX](#ajax)

* [ForbesLindesay/ajax](https://github.com/ForbesLindesay/ajax) — jQuery style ajax in a component form without the huge dependencies.
* [visionmedia/superagent](https://github.com/visionmedia/superagent) — simple fluent HTTP client

<a name="wiki-routing"></a>
## [Routing](#routing)

* [component/url](https://github.com/component/url) — A simple module for parsing urls
* [component/query-string](https://github.com/component/query-string) — Simple key / value pair query-string parser and formatter
* [component/mime](https://github.com/component/mime) — Mime type lookup utility
* [component/path](https://github.com/component/path) — File path utilities
* [component/path-to-regexp](https://github.com/component/path-to-regexp) — Turn an Express-style path string such as `/user/:name` into a regular expression.
* [visionmedia/page.js](https://github.com/visionmedia/page.js) - tiny Express inspired router

<a name="wiki-ui"></a>
## [UI Elements](#ui)

* [component/popup](https://github.com/component/popup) — Component to create a native popup window via window.open()
* [component/progress](https://github.com/component/progress) — A circular progress indicator using canvas
* [component/progress-notification](https://github.com/component/progress-notification) — Toast notifications with progress indicators.
* [component/color-picker](https://github.com/component/color-picker) — Simple colour picker component
* [component/confirmation-popover](https://github.com/component/confirmation-popover) — A popover with OK and cancel buttons
* [component/confirmation-notification](https://github.com/component/confirmation-notification) — A toast notification with OK and cancel buttons
* [component/dialog](https://github.com/component/dialog) — Dialog component with structural styling to give you a clean slate
* [component/tip](https://github.com/component/tip) — tool-tip component, inspired by [tipsy](https://github.com/jaz303/tipsy)
* [component/popover](https://github.com/component/popover) — popover component built on top of Tip.
* [component/sketch](https://github.com/component/sketch) — turn a canvas into a sketch pad
* [component/notification](https://github.com/component/notification) — Simple, style-able toast notifications
* [component/dropdown](https://github.com/component/dropdown) — Drop-down menu component with structural styling
* [component/menu](https://github.com/component/dropdown) — Menu component with structural styling
* [component/counter](https://github.com/component/counter) — A counter, great for displaying number of downloads etc.
* [component/grow](https://github.com/component/grow) — grow textareas as the user types
* [component/overlay](https://github.com/component/overlay) — page overlay, perfect for putting behind a dialog
* [component/confirmation](https://github.com/component/confirmation) — A dialogue with OK/Cancel buttons.

<a name="wiki-dom-manipulation"></a>
## [DOM Manipulation](#dom-manipulation)

* [component/event](https://github.com/component/event) — Low-level DOM event binding
* [component/dom](https://github.com/component/dom) — jQuery inspired DOM traversal / manipulation component
* [component/matches-selector](https://github.com/component/matches-selector) — Check if an element matches a given selector
* [component/domify](https://github.com/component/domify) — Turn HTML into DOM elements x-browser
* [component/escape-html](https://github.com/component/escape-html) — Escape HTML entities in a string
* [component/classes](https://github.com/component/classes) — Cross-browser element class manipulation, utilizing the native `.classList` when possible.
* [component/style](https://github.com/component/style) — Style Canvas renders using CSS
* [component/zest](https://github.com/component/zest) — a fast, lightweight, and extensible CSS selector engine

<a name="wiki-control-flow"></a>
## [Control Flow](#control-flow)

* [component/emitter](https://github.com/component/emitter) — An event emitter, similar to the one built into node
* [component/bus](https://github.com/component/bus) — Application-wide event bus component (a Singleton Emitter).

<a name="wiki-other"></a>
## [Other](#other)
* [component/cookie](https://github.com/component/cookie) — get, set and clear cookies on the client
* [component/clipboard](https://github.com/component/clipboard) — clipboard library
* [component/clipboard-dom](https://github.com/component/clipboard-dom) — make a `<button>` write to the system clipboard
* [component/inherit](https://github.com/component/inherit) — Prototype inheritance utility
* [component/touchit](https://github.com/component/touchit) — Multi-touch event simulation for your browser
* [component/type](https://github.com/component/type) — A less broken typeof (supports date, regexp, arguments and array)
* [component/favicon](https://github.com/component/favicon) — dynamically change a favicon using a data uri string, typically from `canvas.toDataURL()`
* [component/autoscale-canvas](https://github.com/component/autoscale-canvas) — retina-enable an HTML canvas according to `devicePixelRatio`
* [component/assert](https://github.com/component/assert) — Assertion library
* [component/states](https://github.com/component/states) — An object containing states
* [component/countries](https://github.com/component/countries) — An object containing countries
* [component/regexps](https://github.com/component/regexps) — A collection of regular expressions
* [component/history](https://github.com/component/history) — Keep track of and cycle through capped history (chat messages, REPL command-lines etc).
* [component/indexof](https://github.com/component/indexof) — Find the index of an element in an array because ie-sucks
* [component/object](https://github.com/component/object) — `object.keys` because ie-sucks
* [component/escape-regexp](https://github.com/component/escape-regexp) — escape regular expression special characters
* [component/thumb](https://github.com/component/thumb) — Scale an image or data uri within the given dimensions
* [component/bind](https://github.com/component/bind) — Function binding like `function.bind(self)`
* [component/trim](https://github.com/component/trim) — Trims string whitespace
* [component/file](https://github.com/component/file) — File component wrapping the native File and FileReader objects with a higher level API
* [component/moment](https://github.com/component/moment) — Parse, manipulate, and display dates
* [component/string](https://github.com/component/string) — String manipulation
* [component/suggest-email](https://github.com/component/suggest-email) — Email suggestion script
* [component/mousetrap](https://github.com/component/mousetrap) — Handle keyboard events in JavaScript