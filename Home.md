Changes for the next release:

* REST API
* Test -> Scenario rename
* Simplified admin UI
* MultiHydra
* roboHydraHeadType

TODO:

* Summoners:
    * Rename robohydraPicker to simply hydraPicker
    * Add an example plugin to examples/
* Document how to make your own RoboHydraHead inherited classes with roboHydraHeadType
* Add a number of expected assertions for a test?
* Make registerPluginObject work without config ({} by default)
* See if the CSS can be "fixed" so that it's possible to link to anchors in the documentation (right now the header would cover the first bit of the anchored part)
* Add links to the documentation in the admin UI?
* Add a timestamp of the starting time to the admin UI?
* Clearly mark deprecated things:
    * Creating head classes by hand
    * Internal APIs (in particular, registerPluginObject)
    * getParams
    * startTest / stopTest
    * Using "tests" instead of "scenarios" in plugins
    * Any APIs in the admin interface that use the word "test", and the test results
* Have a look at different argument parsing modules:
    * https://github.com/visionmedia/commander.js (updates)
    * https://github.com/isaacs/nopt
    * https://github.com/harthur/nomnom