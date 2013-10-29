# For the next beta

* Test before release
* Think about the URL that goes into the logger log file: it's the possibly rewritten URL, not the one the browser actually sent. This can be confusing, but the rewritten URL can certainly be useful. Maybe add it with a fake header, or simply add another line/field for it?
* New dynamic heads should take precedence? Makes sense, but in that case the logger plugin won't work anymore :-(

# For future versions

* Get rid of "detached" and use "attached" instead?
    * The problem here is that there's a method "attached" already, and that gets overwritten if "attached" is in the list of optional properties.
    * It's also kind of annoying that you can assume that whatever you pass in the constructor will become a property, except "attached" which would be an exception.
* Add a number of expected assertions for a test?
* See if the CSS can be "fixed" so that it's possible to link to anchors in the documentation (right now the header would cover the first bit of the anchored part)
* Have a look at different argument parsing modules:
    * https://github.com/visionmedia/commander.js (updates)
    * https://github.com/isaacs/nopt
    * https://github.com/harthur/nomnom
* Make a standard plugin to simulate slow connections?