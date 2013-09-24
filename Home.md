# Changes for the next release

* REST API
* Test -> Scenario rename
* Simplified admin UI
* MultiHydra
* roboHydraHeadType
* Scenarios can be written in a special directory inside the plugin and they will be automatically loaded (much easier maintenance for plugins with many scenarios)
* New "fixture" module passed to plugins (with only fixture.load)

# For the next beta

* Make registerPluginObject work without config ({} by default)
    * Make sure there are tests for this!
* Refactor _requirePlugin (what about it?)
* Figure out a good way to document changes between releases
* Clearly mark deprecated things (both documentation and usage, if possible):
    * Creating head classes by hand
    * Internal APIs (in particular, registerPluginObject)
    * getParams
    * startTest / stopTest
    * Using "tests" instead of "scenarios" in plugins
    * Any APIs in the admin interface that use the word "test", and the test results

# For future versions

* Add a number of expected assertions for a test?
* See if the CSS can be "fixed" so that it's possible to link to anchors in the documentation (right now the header would cover the first bit of the anchored part)
* Have a look at different argument parsing modules:
    * https://github.com/visionmedia/commander.js (updates)
    * https://github.com/isaacs/nopt
    * https://github.com/harthur/nomnom
* Make a standard plugin to simulate slow connections?