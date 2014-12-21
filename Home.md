# For future versions

* Add the possibility to add a dynamic delay head? Maybe create RoboHydraHeadDelayer?
* Add WebSockets support?
* Separate the documentation so that scenarios get more visibility, probably in their own page
* Find a way to make it evident in the documentation that the configuration file doesn't include heads
* Have a look at different argument parsing modules:
    * https://github.com/visionmedia/commander.js (updates)
    * https://github.com/isaacs/nopt
    * https://github.com/harthur/nomnom
* Add a number of expected assertions for a test?
* Allow RoboHydra to work as an HTTP proxy?
    * Ideally it would be a plugin
    * Maybe it's enough with hijacking a single domain so everything it easier
    * But in the general case, heads would have to be configured for both a domain and a path (but by default reverse proxy?)
* Make a head type that implements the [mountebank](http://www.mbtest.org/docs/gettingStarted) API?
* See if the CSS can be "fixed" so that it's possible to link to anchors in the documentation (right now the header would cover the first bit of the anchored part)


# Release checklist

* Update version in:
    * bin/robohydra.js
    * package.json
    * ChangeLog (also final date and double-check contents)
* Tag in Git
* Update documentation site:
    * Update API documentation: yuidoc
    * docs/index.html
    * docs/tutorial/index.html
    * tutorial/index.html
    * tutorial/advanced/index.html
    * Copy docs/head to docs/<VERSION>
    * docs/NEWVERSION/index.md (add the banner pointing to the HEAD documentation)
    * docs/OLDVERSION/index.md (add the banner pointing to the new version documentation)
    * Make sure docs/NEWVERSION/changes/index.md is up-to-date
    * Remove list of changes from docs/head/changes/index.md
* Release in npm (`npm release`)
* Change back the version numbers from the first block, commit and push