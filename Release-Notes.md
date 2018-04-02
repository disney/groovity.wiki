# Groovity Release Notes

## 2.0.0-rc.17 - April 2, 2018

* Fixes #1 - add test of watch by ID to elasticsearch stressWatch, translate ID to clause for date range query to address 400 error, clean up baseurl after test run
* Closes #2 - add support and unit tests for @XmlSchema and @XmlNs annotations to control namespace prefixes when writing XML, and for passing custom prefixes to write tag and ModelWriter as a map of prefix to uri
* Closes #4 - add support and test for applying @ModelSkip on a class with a String[] of property names
* Closes #5 - moved release related plugins to maven release profile for simpler, faster dev builds
* Closes #6 - transpile groovity-events using npm+babel for IE11 compatibility, set up to publish groovity-events.js to npmjs

## 2.0.0-rc.16 - March 26, 2018

* initial public open-source release