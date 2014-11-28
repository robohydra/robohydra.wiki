# For future versions

* Make a checklist of things to test for the command-line tool (or try to write automated tests?)
* Make the error clearer in registerPluginObject when not passing the correct params
* Create a "follow" method, similar to "chain" but called on the target response. Mark "chain" as deprecated because confusing.
* Make a head type that implements the [mountebank](http://www.mbtest.org/docs/gettingStarted) API
* Have a look at different argument parsing modules:
    * https://github.com/visionmedia/commander.js (updates)
    * https://github.com/isaacs/nopt
    * https://github.com/harthur/nomnom
* Separate the documentation so that scenarios get more visibility, probably in their own page
* Find a way to make it evident in the documentation that the configuration file doesn't include heads
* Add WebSockets support?
* Add a number of expected assertions for a test?
* Allow RoboHydra to work as an HTTP proxy?
    * Ideally it would be a plugin
    * Maybe it's enough with hijacking a single domain so everything it easier
    * But in the general case, heads would have to be configured for both a domain and a path (but by default reverse proxy?)
* See if the CSS can be "fixed" so that it's possible to link to anchors in the documentation (right now the header would cover the first bit of the anchored part)


# Release checklist

* Update version in:
    * bin/robohydra.js
    * package.json
* Tag in Git
* Make sure the ChangeLog has the final date and version number
* Update documentation site:
    * Update API documentation: yuidoc
    * Update docs/head/changes/index.md
    * Copy docs/head to docs/<VERSION>
    * docs/index.html
    * docs/tutorial/index.html
    * tutorial/index.html
    * tutorial/advanced/index.html