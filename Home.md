# Changes for the next release

* REST API
* Test -> Scenario rename
* Simplified admin UI
* MultiHydra
* roboHydraHeadType

# For the next beta

* Make registerPluginObject work without config ({} by default)
    * There seems to be nothing to do? See change in pluginInfoObject in helpers.js
    * Make sure there are tests for this!
* Refactor _requirePlugin
* Add a timestamp of the starting time to the admin UI?
* Add links to the documentation in the admin UI?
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