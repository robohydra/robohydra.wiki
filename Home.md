# For the next beta

* Test before release
* Think about the URL that goes into the logger log file: it's the possibly rewritten URL, not the one the browser actually sent. This can be confusing, but the rewritten URL can certainly be useful. Maybe add it with a fake header, or simply add another line/field for it?
* Should the req.url contain the query parameters?
    * It's nice that the original, untampered-with URL is available (order of query parameters or whatever)
    * It's dangerous to change because some things, like caches or whatever, might depend on it
    * If it's really that annoying, there could be a req.urlPath or something without the "?" and what follows it
* Make the fucking setHeaderHost true by default?
* Add a Status code to the dynamic head interface (for static heads)?
* New dynamic heads should take precedence? Makes sense, but in that case the logger plugin won't work anymore :-(
* Get rid of "detached" and use "attached" instead?

# For future versions

* Add a number of expected assertions for a test?
* See if the CSS can be "fixed" so that it's possible to link to anchors in the documentation (right now the header would cover the first bit of the anchored part)
* Have a look at different argument parsing modules:
    * https://github.com/visionmedia/commander.js (updates)
    * https://github.com/isaacs/nopt
    * https://github.com/harthur/nomnom
* Make a standard plugin to simulate slow connections?