# Groovity Release Notes

## 2.0.0-rc.19 - April 20, 2018

* Closes #3 - implement store and delete for http data sources with standard REST semantics
* Fixes #12 - fix npm build and npm/browser cross-compatibility of groovity-events-client js module
* Closes #14 - add ModelTemplateWriter to support template-based serialization of Models
* Fixes #15 - moves WebSocket and Ws tag to standalone module so core groovity can startup without javax websocket api
* Fixes #16 - remove startup check to allow groovity run on only packaged compiled scripts
* Make type conversion more reliable for numbers, dates and strings, log type conversion errors
* Speed up XML parsing by avoiding intermediate translation step

## 2.0.0-rc.18 - April 10, 2018

* Fixes #8 - strip default port from URLs before http request, use more reliable logic for generating host for signature string, resolves issues with servlet-admin in AWS
* Fixes #9 - http tag now applies Content-Type charset to entity for reliable encoding
* Fixes #10 - http tag now generates XML body from arbitrary object models when Content-Type is xml derivative
* Fixes #11 - change configurator order of precedence so that system properties override file properties for application config

## 2.0.0-rc.17 - April 2, 2018

* Fixes #1 - add test of watch by ID to elasticsearch stressWatch, translate ID to clause for date range query to address 400 error, clean up baseurl after test run
* Closes #2 - add support and unit tests for @XmlSchema and @XmlNs annotations to control namespace prefixes when writing XML, and for passing custom prefixes to write tag and ModelWriter as a map of prefix to uri
* Closes #4 - add support and test for applying @ModelSkip on a class with a String[] of property names
* Closes #5 - moved release related plugins to maven release profile for simpler, faster dev builds
* Closes #6 - transpile groovity-events using npm+babel for IE11 compatibility, set up to publish groovity-events.js to npmjs

## 2.0.0-rc.16 - March 26, 2018

* initial public open-source release
