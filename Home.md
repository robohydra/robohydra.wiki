# For the next beta

* Test before release
* Think about the URL that goes into the logger log file: it's the possibly rewritten URL, not the one the browser actually sent. This can be confusing, but the rewritten URL can certainly be useful. Maybe add it with a fake header, or simply add another line/field for it?
* Should the req.url contain the query parameters?
* Update the usecases page ("tests" -> "scenarios") together with the release
* Check if in responses (RoboHydraHeadStatic) there's any property that isn't content, contentType or status

# For future versions

* Add a number of expected assertions for a test?
* See if the CSS can be "fixed" so that it's possible to link to anchors in the documentation (right now the header would cover the first bit of the anchored part)
* Have a look at different argument parsing modules:
    * https://github.com/visionmedia/commander.js (updates)
    * https://github.com/isaacs/nopt
    * https://github.com/harthur/nomnom
* Make a standard plugin to simulate slow connections?