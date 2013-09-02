Changes for the next release:

* REST API
* Test -> Scenario rename
* Simplified admin UI
* MultiHydra

TODO:

* Draw a diagram for summoners, RoboHydra, and give proper names to things
* Remake the comics with decent lettering?
* Write a tutorial for summoners?
* Document how to make your own RoboHydraHead inherited classes with roboHydraHeadType
* Add an example plugin for summoners to examples/
* Add a number of expected assertions for a test?
* Make registerPluginObject work without config ({} by default)
* See if the CSS can be "fixed" so that it's possible to link to anchors
* Add links to the documentation in the admin UI?
* Clearly mark deprecated things:
    * Creating head classes by hand
    * Internal APIs (in particular, registerPluginObject)
    * getParams
    * startTest / stopTest
    * Using "tests" instead of "scenarios" in plugins
    * Any APIs in the admin interface that use the word "test", and the test results
