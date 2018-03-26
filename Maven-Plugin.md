# groovity-maven-plugin

Groovity provides Maven integration with three distinct mojos to support development, testing and packaging.

All three mojos extend from a common base class that supports the following shared configuration options

**groovitySourceDirectory**

defines the home folder for groovity sources, defaults to *src/main/groovity*

**failOnError**

determines whether groovity compile errors should break the build, defaults to *true*

**systemProperties**

Used to set system properties, for example to satisfy conf blocks for testing.  
A magic system property *groovity.defaultBinding* can also be used to pass in a JSON blob of literals to populate the default binding.

```
<systemProperties>
	<groovity.defaultBinding>{
		"jdbcURL":"jdbc:h2:mem:test;MODE=MySQL;DATABASE_TO_UPPER=false;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE"
	}</groovity.defaultBinding>
  <myAppProperty>someValue</myAppProperty>
</systemProperties>
```

## Run

The run mojo starts a local web server and interactive shell which will automatically pick up changes to groovity scripts in both the source and test directory.  Web and websocket endpoints can be accessed via the configured port, and any application or test scripts that don't depend on a servlet request can be executed via the command line prompt.

**groovityTestDirectory**

defines the home folder for groovity test scripts, defaults to *src/test/groovity*

**port**

defines the HTTP port for the embedded server, defaults to *9880*

**path**

Optionally specify a single or comma-separated list of paths to execute instead of an interactive shell

**sources**

Can be used to specify one or more additional source directories to be loaded, for example with local environment setup or utility scripts; these will be loaded in addition to source and test folders during the execution of groovity:run, but will not be referenced in the test or package plugin

```
<execution>
	<id>default-cli</id>
	<goals>
		<goal>run</goal>
	</goals>
	<configuration>
		<sources>
  		<source>src/env/local</source>
  		<source>src/util/groovity</source>
  	</sources>
	</configuration>
</execution>
```


## Test

The test mojo executes test scripts during the maven test lifecycle phase, and for servlet projects spins up a local webserver available for testing using HTTP methods.  
It supports 3 additional configuration options:

**groovityTestDirectory**

defines the home folder for groovity test scripts, defaults to *src/test/groovity*

**port**

defines the HTTP port for testing groovity-servlet projects, defaults to *9880*

**path**

Optionally specify a single or comma-separated list of test paths to execute (defaults to executing all tests)

**sources**

Can be used to specify one or more additional source directories to be loaded, for example with test environment setup scripts; these will be loaded at test time but not at run or package time

```
<execution>
	<id>groovityTest</id>
	<goals>
		<goal>test</goal>
	</goals>
	<configuration>
		<sources>
  		<source>src/env/test</source>
		</sources>
		<systemProperties>
			<groovity.ignoreStatusCodes>401</groovity.ignoreStatusCodes>
		</systemProperties>
	</configuration>
</execution>
```

### Interactive test development

The test mojo also offers an interactive mode; in this mode the test environment starts up and initializes, and waits for command line instructions to execute individual or all tests in an iterative manner, where you can tweak test or app code, compile and rerun tests without the overhead of a complete shutdown/startup.  
This facilitates rapid test development and test-driven development, especially for complex applications with significant startup or test preparation costs.  To enter interactive test mode set the
system property interactive=true:

```
mvn test -Dinteractive=true
```

As of groovity 1.3.0, for pure groovity projects the same effect can be achieved by using the groovity:run plugin which also loads test scripts, but in a mixed java application that might set up other components as part of a standard maven test lifecycle that are used by groovity test scripts this remains a powerful tool.

## Package

The package mojo allows you to generate compiled jar files from your groovity scripts, e.g. to embed within a WAR file for a binary-only deployment.  It supports one additional configuration option:

**groovityJarDirectory**

defines the output folder where JAR files should be saved, defaults to "${project.build.directory}/${project.build.finalName}/WEB-INF/groovity-classes"
