# jQuery Migrate Helper

Bundles [jQuery Migrate](https://github.com/jquery/jquery-migrate), a helper
tool to debug and fix compatibility problems with newer jQuery versions in legacy
projects.

Those libraries ship in two variants:

- The minified version to silently workaround compatibility problems
- The un-minified version to nag into the browser console

Backdrop core currently provides 3 different major versions of jQuery (1.x,
3.x and 4.x).

However, jQuery 1.x is no longer officially supported and deprecated in
Backdrop core.

## What jquery-migrate can do for you

### Maintainers

If you maintain a module with legacy code, and you're not sure, if it works with
3.x or 4.x, install this module on your dev instance, disable JavaScript
aggregation on admin/config/development/performance, and make sure you switch to
jQuery v3 (or v4) on admin/config/development/jquery.
Then click through what your module provides and have a close look on any
deprecated nagging in the browser console.

jQuery migrate will provide helpful logging like for example `JQMIGRATE: jQuery.fn.bind() is
deprecated` or `JQMIGRATE: jQuery.isFunction() is deprecated`.
The console trace will help you to find, where those deprecated functions are
used.

Additional info about what to do to fix it can be found in the official
[jQuery API documentation](https://api.jquery.com/category/deprecated/)

### Site owners

If you're a site owner and use a module, that doesn't seem ready, yet, but
you prefer to use a more recent and supported version:
Enable the newer jQuery version on admin/config/development/jquery and
*disable* jQuery migrate *logging* on admin/config/development/jquery-migrate.
In that case, there's no nagging in console, the library will just silenty
workaround any problems.

However, if it's about a contrib project, it's highly recommended to report such
problems in the module's issue queue. The project's maintainer might not be
aware of the problem.

## Installation

- Install this module using the official [Backdrop CMS instructions](https://docs.backdropcms.org/documentation/extend-with-modules)

If you haven't, yet, switch to the newer jQuery version on admin/config/development/jquery

## Issues

Bugs and feature requests should be reported in the [Issue Queue](https://github.com/backdrop-contrib/jquery_migrate/issues)

## Current Maintainers

- [Indigoxela](https://github.com/indigoxela)

## Credits

jQuery Migrate uses a [custom license](https://github.com/jquery/jquery-migrate/blob/main/LICENSE.txt)
and is maintained on GitHub by the same team that also maintains jQuery.

## License

This project is GPL v2 software. See the LICENSE.txt file in this directory for complete text.
