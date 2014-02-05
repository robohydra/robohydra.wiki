# For future versions

* Add a way to specify the port in the configuration file
* Find a way to make it evident in the documentation that the configuration file doesn't include heads
* Add a small generator/template for plugins/scenarios?
* Allow RoboHydra to work as an HTTP proxy?
    * Ideally it would be a plugin
    * Maybe it's enough with hijacking a single domain so everything it easier
    * But in the general case, heads would have to be configured for both a domain and a path (but by default reverse proxy?)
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