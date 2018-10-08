# Groovity

Groovity is a JVM-based programming language and runtime engine that builds on the open-source Groovy scripting language.  Groovity source files have the extension ".grvt" to distinguish them from standard groovy or grails source files, as groovity introduces new syntax and built-in functions that will not work in a standard groovy environment.  Groovity was designed to support high-performance web site and REST API development, but the core language can also be used outside a servlet context, on the command line or embedded in other applications.

The key enhancements Groovity adds to Groovy include

* Streaming template objects
* Declarative arguments syntax for validating and coercing input from servlet requests or command line
* Extensible tagging API to create global functions and re-usable template logic
* Rich core tag set including HTTP/REST and WebSocket consumers and pull-through caching
* Strict decoupling of scripts in isolated classloaders with runtime compilation and linking
* Lifecycle enhancements including static initializers and destructors, and pre-runtime load() phase for fast failure
* Management utilities for runtime compilation, troubleshooting, and performance profiling
* Access to binding, tags, load and run methods from inner classes
* Modular packaging allows composition of rich applications from reusable components

Begin your journey with Groovity on the [Getting Started](Getting-Started) page

Next you should acquire an understanding of [Core Concepts](Concepts)

Once you've covered those bases, more advanced topics are also documented
* [Caching](Caching) in-depth coverage of caching
* [Http Client](Http) in-depth coverage of http client operations
* [Async](Async) in-depth coverage of multithreaded programming
* [Web Sockets](WebSockets) using client and server web sockets
* [Traits](Traits) developing classes with multiple inheritance
* [Release Notes](Release-Notes) groovity version release notes

Groovity is comprised of several different modules

* [groovity-core](Core) the basic language compiler, runtime and core tag library, can be incorporated as a library in any application
* [groovity-servlet](Servlet) a servlet built on groovity-core that offers simple declarative configuration of JAX-RS style URL paths, security, cors, content negotiation and more
* [groovity-maven-plugin](Maven-Plugin) a maven plugin allowing you run groovity scripts on the command line, to write and execute unit tests in groovity, and package compiled groovity scripts into jar or war files
* [groovity-jar-runner](Jar-Runner) generate a standalone executable jar with embedded jetty server for a groovity application
* [groovity-data](Data) a data abstraction framework for scalable applications
* [groovity-events](Events) a framework for async client/server event multiplexing over a websocket
* [groovity-sample-webapp](Sample-Webapp) an application demonstrating how to build a REST API or web pages in a java webapp built on groovity-servlet and groovity-data
* [groovity-servlet-admin](Servlet-Admin) a groovity module offering cluster administration, monitoring and troubleshooting features for groovity webapps
* [groovity-sql](SQL) a groovity module offering simple access to container-managed or scripted SQL datasources
* [groovity-elasticsearch](Elasticsearch) a groovity-data data source implementation for Elasticsearch
* [groovity-standalone](Standalone) an executable jar that allows you to develop and run groovity scripts without using maven
* [groovity-portal](Portal) a web portal framework built in groovity offering administration of users, groups, roles and configuration
* [groovity-sample-portal](Sample-Portal) a small sample portal built using the groovity-portal framework
* [groovity-crypto](Crypto) a groovity module offering simple encrypt/decrypt method for working with sensitive data
* [groovity-data-service](https://github.com/disney/groovity/tree/develop/groovity-data-service) a general purpose REST API for groovity-data based models