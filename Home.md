# Changes for the next release

* REST API
* Test -> Scenario rename
* Simplified admin UI
* MultiHydra
* roboHydraHeadType
* Scenarios can be written in a special directory inside the plugin and they will be automatically loaded (much easier maintenance for plugins with many scenarios)
* New "fixture" module passed to plugins (with only fixture.load)

# For the next beta

* Test before release

# For future versions

* Add a number of expected assertions for a test?
* See if the CSS can be "fixed" so that it's possible to link to anchors in the documentation (right now the header would cover the first bit of the anchored part)
* Have a look at different argument parsing modules:
    * https://github.com/visionmedia/commander.js (updates)
    * https://github.com/isaacs/nopt
    * https://github.com/harthur/nomnom
* Make a standard plugin to simulate slow connections?