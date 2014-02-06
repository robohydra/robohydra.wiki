# For future versions

* Merge Request/Response object API documentation with the generated one and publish everything
* Check if serveStaticFile has a bug with filenames containing "?"
* Have a look at different argument parsing modules:
    * https://github.com/visionmedia/commander.js (updates)
    * https://github.com/isaacs/nopt
    * https://github.com/harthur/nomnom
* Add a number of expected assertions for a test?
* Make a standard plugin to simulate slow connections?
* Find a way to make it evident in the documentation that the configuration file doesn't include heads
* Allow RoboHydra to work as an HTTP proxy?
    * Ideally it would be a plugin
    * Maybe it's enough with hijacking a single domain so everything it easier
    * But in the general case, heads would have to be configured for both a domain and a path (but by default reverse proxy?)
* See if the CSS can be "fixed" so that it's possible to link to anchors in the documentation (right now the header would cover the first bit of the anchored part)
