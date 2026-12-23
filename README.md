ember-mobile-menu
==============================================================================

[![Ember Observer Score](https://emberobserver.com/badges/ember-mobile-menu.svg)](https://emberobserver.com/addons/ember-mobile-menu)

An [ember-cli](http://www.ember-cli.com) addon providing a draggable sidebar specifically tailored to mobile devices.

Both a left and a right menu are supported. Dragging is supported through touch events as supported by any modern (mobile) browser. The sidebar provides an empty canvas suitable for any content.

Requirements
------------------------------------------------------------------------------
* Ember.js v3.28 or above
* Ember CLI v3.12 or above
* ember-concurrency v3.x or v4.x
* tracked-built-ins v3.x
* ember-auto-import v2.x

**NOTE:** This addon depends on [ember-primitives](https://ember-primitives.pages.dev). Some ember-primitives components use the `element` keyword, which is built in from ember-source 7.1. `ember-mobile-menu` does not use those components, so it needs no polyfill. If your app is on an older ember-source and imports them itself, add [the `element` polyfill](https://ember-primitives.pages.dev/1-get-started/index.md#ember-older-than-71).

**NOTE:** This addon utilizes ResizeObservers. If you require support for older browser you can install a ResizeObserver polyfill like [ember-resize-observer-polyfill](https://github.com/PrecisionNutrition/ember-resize-observer-polyfill).

Installation
------------------------------------------------------------------------------

From your application directory run: 

`ember install ember-mobile-menu`

Documentation
------------------------------------------------------------------------------
https://nickschot.github.io/ember-mobile-menu

Contributing
------------------------------------------------------------------------------

See the [Contributing](CONTRIBUTING.md) guide for details.

Copyright and license
------------------------------------------------------------------------------

Code and documentation copyright 2018 Nick Schot. The code is released under [the MIT license](LICENSE.md).
