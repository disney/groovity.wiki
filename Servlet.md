# groovity-servlet

Groovity servlet allows you to leverage the Groovity language to handle HTTP
requests, including security and content negotiation, and generate HTTP responses.
It is suitable for building standard web sites or REST APIs.

From a coding perspective groovity servlet acts just like regular groovity,
except that the "request" and "response" objects are automatically added to the
binding.  In addition groovity servlet allows you to define a static configuration
map in your script that configures web-related features.

For example, the bare minimum configuration to create an HTTP endpoint is to define a
URL path pattern and output type.
```
static web=[
  path:'/index.html',
  output:'text/html'
]
```

* [URL paths](#paths)
* [HTTP Methods](#methods)
* [Parameters](#parameters)
* [Generating Response](#output)
* [Error Handling](#errors)
* [Content Negotiation](#negotiation)
* [Restricting and Parsing Input](#input)
* [Security](#security)
  * [CORS](#cors)
  * [Basic Auth](#basic)
  * [Digest Auth](#digest)
  * [Signature Auth](#sig)
  * [Mixed Auth](#mix)
  * [Custom Verifier](#verifier)
  * [Auth Policy](#policy)
* [Configuration](#configuration)
  * [Java extensions](#extensions)

## <a name="paths"></a>URL Paths

A script can define a single 'path' or multiple 'paths' which are used to route requests
to the appropriate script.
Paths are actually [JAX-RS Path Patterns](https://docs.oracle.com/javaee/6/api/javax/ws/rs/Path.html)
which allow you to resolve path elements to variables.

```
static web=[
  paths:[
    '/notes/',
    '/notes/{id}'
  ],
  output:'text/html'
]
```

Any path variables declared in your web config are automatically placed in the groovy binding
as strings; you can use an "args" declaration to coerce or validate path variables.

## <a name="methods"></a>HTTP Methods

By default, a groovity servlet script will accept any HTTP method in a request; you can programmatically react to the method by calling *request.method*.  However you can also declare supported methods in the web configuration; this will block any other methods from reaching your script, and also allows you to isolate processing for different methods in separate scripts even if they apply to the same path pattern.

For example, you could break out POST and GET processing for the same path pattern into two scripts:

```
static web=[
  path:'/notes',
  method:'GET'
]
//do GET processing
```

And a second script:

```
static web=[
  path:'/notes',
  method:'POST'
]
//do POST processing
```

You may also choose to support multiple specific methods in a single script, e.g.

```
static web=[
  path:'/notes/{id:\\d+}',
  methods:['PUT','DELETE']
]
switch(request.method){
  case 'PUT':
    //do PUT processing
    break;
  case 'DELETE':
    //do DELETE processing
    break;
}
```

## <a name="parameters"></a>Parameters

By default, only path parameters are placed in the groovy binding, and request parameters
can be accessed via the "request" object in the binding.  However, you can leverage
the Groovity Argument Binding Framework to provide defaulting, type coercion and
validation for request parameters, and have the resulting clean values placed in the binding.

```
static web=[
  path:'notes/{id}',
  output:'text/html'
]

static args=[
  id: int.class,   // will coerce id to an integer and throw an error if it can't
  language: "en", // will place value of "language" parameter in the binding if present, or will default to "en"
  offset: 0,     // coerce value of "offset" parameter to an integer in the binding, or default to 0
  term: String[].class // require one or more parameters named "term" - single param gets autoboxed to list
]
```

## <a name="output"></a>Generating response

There are several ways to generate a response in a Groovity Servlet script.  One way is to leverage streaming templates; you can return a streaming template from a script and it will render to the response

```
static web=[
  path:'/hello',
  output:'text/html'
]
<~
<html><body>Hello World</body></html>
~>
```

You can easily separate out the template into a separate file from the web controller and invoke it using the run method.

```
/* /templates/hello.grvt */
<~
<html><body>Hello ${name}</body></html>
~>
```

Here the controller places any required variables in the groovy binding before invoking the template

```
static web=[
  path:'/hello',
  output:'text/html'
]

name = "World"
run('/templates/hello')
```

You can also leverage the *write* tag to programmatically write to the response

```
write{'<ul>'}
myList.each{ item ->
  write{<~
    <li><a href="/items/${item.id}">${item.name}</a></li>
  ~>}
}
write{'</ul>'}
```

You can also serialize maps, lists, beans or models to the response if you are generating JSON or XML

```
write(value: [
    abc: 123,
    foo: 'bar',
    embedxml: write(
        to:'',
        format: 'xml',
        root: 'pqr',
        value:[
          xyz: 789,
          in: 'out'
        ]
    )
  ],
  format: 'json',
  pretty:true
)
```

The above would print out JSON with an embedded XML strings

```
{
	"abc" : 123,
	"foo" : "bar",
	"embedxml" : "<pqr><xyz>789<\/xyz><in>out<\/in><\/pqr>"
}
```

The write tag by default will detect the response content type and choose the right format if you do not explicitly declare it

```
static web=[
	path: '/varied',
	charset: 'UTF-8',
	outputs: ['application/json', 'application/xml']
]

write(value: [ abc: 123, foo: 'bar'], root:'doc', pretty:true)
```

If you call the above script with an *Accept: application/xml* header you will get an XML response

```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<doc>
	<abc>123</abc>
	<foo>bar</foo>
</doc>
```

If you call it with an *Accept: application/json* header or no Accept header (first declared output is default) you will get JSON

```
{
	"abc" : 123,
	"foo" : "bar"
}
```

See Content Type Negotiation below for more details on varying response output.

To omit the XML declaration for XML responses, add the omitXmlDeclaration flag to your static web block

```
static web=[
	path: '/varied',
	charset: 'UTF-8',
	output: 'application/xml',
	omitXmlDeclaration: true
]

write(value: [ abc: 123, foo: 'bar'], root:'doc', pretty:true)
```

This will respond with just the xml document root element

```
<doc>
	<abc>123</abc>
	<foo>bar</foo>
</doc>
```

If the value for the write tag is a java bean or Model, the write tag will respect JAXB annotations for generating XML output, and will also honor @ModelOrder and @ModelSkip annotations for controlling the order in which fields are serialized, or for bypassing certain properties.  The write tag can also accept a set of *ModelFilters* to dynamically transform the data as it is written.

```
write(
	value: [ abc: 123, foo: 'bar'],
	root: 'doc',
	format: 'xml',
	pretty: true,
	filter: [
		ModelFilter.transform(Integer.class){ "${it/100}%" },
		ModelFilter.exclude('foo'),
		ModelFilter.add('xyz'){ it.abc * 3.0 }
	]
)
```

would generate

```
<doc>
  <xyz>369.0</xyz>
  <abc>1.23%</abc>
</doc>
```

Sometimes you may have rather complicated logic for generating a response, and an exception late in the process can yield a partial response without an appropriate error status because the http response has already been committed.  Groovity gives you the option to define a buffer with a web endpoint; the buffer will capture up to a certain amount of output before committing the response, so that you have a chance to catch those late-breaking exceptions and avoid serving partial responses.

```
static web=[
	path: '/buffered',
	charset: 'UTF-8',
	output: 'application/json',
	buffer: '1MB'
]
```

Buffer sizes represent the maximum amount of data that will be buffered before committing the response, and can be expressed in KB, MB or GB; after committing, the buffer is discarded and further output is no longer buffered.  You may also specify *buffer: true* to allow unlimited buffering, although this could lead to memory pressure if the size of responses is not naturally bounded.

## <a name="errors"></a>Error Handling

Groovity is compatible with standard servlet error handling mechanisms, including the routing of thrown exceptions and "response.sendError()" calls to error pages specified in web.xml.  

```
//example of 3 different approaches to triggering an error page
try{
 //...
}
catch(FileNotFoundException e){
    response.sendError(404);
}
catch(TimeoutException e){
    response.sendError(502,"Backend service timed out");
}
catch(NullPointerException e){
    // throwing will cause a 500 response unless a specific mapping is set up at the application level
    throw e;
}
```

As part of your web configuration you can override the application default error pages with your own:

```
static web=[
  path:'/index.html',
  output:'text/html',
  errorPage: '/index-error.html'
]
```

Groovity provides a convenient "error" bean in the binding for error pages to access information about the error condition

```
String uri = error.uri; //never null
Integer status = error.status; //never null
String reason = error.reason; //can be null; may be Exception class name or custom reason passed to sendError
String message = error.message; //can be null; may be Exception message or message passed to sendError
Exception cause = error.cause; //can be null; will be populated if error page was caused by thrown exception
Class scriptClass = error.scriptClass; //can be null (e.g. if no script found)
String scriptPath = error.scriptPath; //can be null
```

Groovity Servlet provides an API called GroovityErrorHandler that can be used to customize handling of errors before they are thrown to the servlet container; the default implementations manage translation of certain types of common exceptions to HTTP status codes and performs condensed logging of errors.  In order to further customize the handling of errors, you can provide a custom implementation of com.disney.groovity.servlet.error.GroovityErrorHandlerChainDecorator and specify the class name in the servlet init-param "errorHandlerChainDecorator" or via the system property "groovity.errorHandlerChainDecorator", or install it using the java service loader mechanism.  You can also configure a list of numberic HTTP error status codes to ignore in logging, for example to avoid noise in production logs from request errors like 401, 400 and 404, using the system property "groovity.ignoreStatusCodes".  By default all error responses are logged to provide transparency during development.

You may also leverage the groovity-error-page module, which contains a preconfigured error page that in installed using the java service loader; this will take precedence over error-page declarations in web.xml, but you can still override it at the level of an individual endpoint.  You can also install a custom global error page using the groovity-error-page module by specifying a system property "groovity.errorPage" that points to the web path of the desired script; this is an alternative to using web.xml to define a custom global error page.  You can also choose to wrap the default groovity-error-page with a custom tag in order to simply skin the HTML output of the error page to match your application, by specifying a system property "groovity.errorPageTag"; this will invoke your custom html skin as a tag with the default error page output as a body.  This presumes you have already implemented your application page shell as a custom tag.


## <a name="negotiation"></a>Content Negotiation

The HTTP protocol defines mechanisms for a client to tell the server about what it would like to receive, giving the server the opportunity to craft a response appropriate to that client.  This is called "Content Negotiation".  The core use cases for this are to allow a single URL to return either a different content type based on client preference (e.g. xml or json), a different character encoding (e.g. UTF-8 or ISO-8859-1), or a different content language (e.g. fr or en).  Another common use case for content negotiation is to serve optimized markup based on the type of device making the request.  For all of these use cases, HTTP includes a special "Vary" header that instructs intermediate caches what dimensions a response might negotiate over, to guarantee that the cache will handle requests for different representations, languages or character sets separately.

Groovity allows you to define either a single (non-Varied) output type, language and character set for a GSP or script, or you can define a list of each to indicate Variations you are prepared to produce based on Content Negotation.  Groovity automatically manages the Vary header in the response so you don't have to worry about messing up downstream caches.
If you have established any variations for your GSP or groovy script, at runtime you will find a "variant" object in the binding with a description of the negotiated variant for the current request.

### Content Type Negotiation

To define a single static content type for a script one can use an "output" declaration
```
static web = [
  path: '/somePath',
  output: 'text/html'
]
```

To define a list of supported outputs and trigger a "Vary: Accept" response header (the first is default if the current request does not specify an Accept header):
```
static web = [
  path: '/somePath',
  outputs: [
    'text/html',
    'application/xml'
  ]
]
```

To then produce the actual variations you can test the variant in the binding:
```
if(variant.output=='application/xml'){
  write{<~ <doc>someoutput</doc> ~>};
}
else{
  write{<~ <html><body>someoutput</body></html> ~>};
}
```

### Character Set Negotiation

To define a single static character set for a gsp to use in generating responses, one can use a "charset" declaration
```
static web = [
  path: '/somePath',
  output: 'text/html',
  charset: 'UTF-8'
]
```
To define a list of supported character sets and trigger a "Vary: Accept-Charset" response header (the first will be default if no "Accept-Charset" header is in the request)
```
static web = [
  path: '/somePath',
  output: 'text/html',
  charsets: [
    'UTF-8',
    'ISO-8859-1'
  ]
]
```
The character set negotiation is handled transparently by the framework, meaning the content type header is automatically updated with the negotiated character set and the response writer is also set up with the proper encoding.  You therefore shouldn't need to care too much about which one was selected, but you can always find out if you are curious by accessing "variant.charset".

### Content Language Negotiation

To define a single content language that applies to all possible responses, you can use a language declaration
```
static web = [
  path: '/somePath',
  output: 'text/html',
  language: 'en'
]
```
To define a list of supported languages and trigger a "Vary: Accept-Language" response header (if no "Accept-Language" header is present in the request, the server default Locale will be used; if it does not match one of the supported languages then the first listed will be default)
```
static web = [
  path: '/somePath',
  output: 'text/html',
  languages: [
    'en',
    'fr',
    'de'
  ]
]
```

To produce the appropriate text in the response you can use the value of "variant.language".
```
write(value: myContentSource.getText(variant.language))
```

### Arbitrary Header Negotation

You may also want to create some additional variations based on other HTTP headers; for example if you are using Varnish for device detection, you may produce different markup based on the value of the "X-UA-Device" header.  In order to avoid any headaches managing the Vary header (which may have a number of other components), Groovity Servlet supports vary declarations:
```
static web = [
  path: '/somePath',
  output: 'text/html',
  vary: 'X-UA-Device'
]
```

You can also specify a list of custom headers that should all be added to the response Vary header
```
static web = [
  path: '/somePath',
  output: 'text/html',
  varies: [
    'X-UA-Device',
    'X-USER-DEMOGRAPHIC'
  ]
]
```

You can also test for the values of these headers using the variant object:

```
if(variant['X-UA-Device'].startsWith('tablet')){ ... }
```

## <a name="input"></a>Restricting and Parsing Input

For PUT and POST endpoints, you can restrict what content types you will allow incoming requests to declare using a static web inputs declaration.  The groovity *parse* tag will automatically detect and parse either JSON or XML request bodies into Map and List structures

```
static web=[
	path: '/widgets',
	inputs: ['application/json', 'application/xml'],
	method: 'POST'
]
def inputData = parse(value: request)
```

You can also parse directly into a domain class instead of plain collections; the parse tag will honor JAXB-annotated domain classes for parsing XML.

```
def inputData = parse(value: request, to: MyBean.class)
```

## <a name="security"></a>Security

Groovity offers server side implementations of Basic, Digest and Signature authentication as specified in IETF RFC 2617 and draft-cavage-http-signatures-04.  This provides for a wide range of authentication options, as well as plug ins for access control logic to allow applications to enforce granular permissions once a request is authenticated.  In addition to these three standard authentication mechanisms, Groovity supports a “policy” authentication which allows configuration to be shared across multiple endpoints, either with a single endpoint acting as the master policy and the others pointing to it, or externalized in an XML configuration file that can be modified at runtime.

When producing REST APIs for browser clients one will also need to be able to set up CORS to control cross-origin security; Groovity has a declarative syntax for CORS that works hand in hand with Authentication to provide a complete security solution.

### <a name="cors"></a>CORS

If you are implementing security for a REST API, you might want to customize the CORS access control for the endpoints.  Groovity offers a declarative CORS configuration syntax that can be used alongside auth declarations for complete control over security.

At its most simple, you can enable CORS requests for a script by declaring an empty CORS configuration; this will establish default permissive CORS behavior such as allowing GET, POST and HEAD requests from any origin, and accepting any headers the client wants to send.

```
static web = [
  path: '/somePath',
  output: 'text/html',
  cors: [:]
]
```

You can add additional configuration options to limit the possible origin domains; to specify the allowed HTTP methods for CORS requests, to restrict what headers a client can submit, to expose custom response headers to clients, to allow clients to send cookies with AJAX requests, and to control the length of time that CORS preflight requests can be cached by a browser.

```
static web = [
  path: '/somePath',
  output: 'text/html',
  cors: [
            origins:["https://google.com:*","*.go.com","localhost:8080"],
             headers:["Date","Content-Type","Signature"],
             exposed:["Etag","Digest"],
             methods:["GET","PUT","DELETE"],
             credentials:true,
             maxAge:3600
  ]
]
```

Origins may contain an explicit scheme (http or https), otherwise both will be allowed; they may also contain a specific port number or :* to allow any port, otherwise only port 80 is accepted.  A wildcard may be used at the beginning of a domain to allow subdomains access as well.

You can also reference a CORS declaration in one script from another in order to re-use the same configuration using a CORS policy declaration.

```
static web = [
  path: '/somePath',
  output: 'text/html',
  cors: [policy:"/lib/myCorsPolicy"]
]
```

### <a name="basic"></a>Basic Auth

The earliest and most primitive form of HTTP authentication, which transmits passwords in an easily reversed Base64 encoding across the wire, once fell out of favor in deference to the more innately secure Digest authentication.  However Basic is making a comeback as more and more APIs are delivered exclusively over SSL, which mitigates the concern of passwords being snooped off the network.  Widely supported by browsers and simple to implement in any client.

The most simple form of basic authorization is to actually hard-code credentials in the application – this is where you might start when first developing and testing an API.

```
static web = [
  path: '/somePath',
  output: 'text/html',
  auth: [
    type:"basic",
    realm:"My Protected Service Name ...",
    passwords:[
                user1:"user1pass",
                user2:"user2pass"
    ]
  ]
]

<~Hello ${request.remoteUser}!~>
```

There are some elements here that are common whether you are implementing basic, digest or signature authorization; the static “web.auth” declaration is used to configure all types of authorization, and a successful authorization populates the UserPrincipal and RemoteUser attributes of the servlet request; this will contain the authorized username for basic or digest authorization, or the keyId for signature auth.

Hard-coding password databases won’t get you too far in the real world of course, so you can plug in a PasswordChecker implementation  that integrates with other authentication logic or services.  The PasswordChecker can be any java class name accessible to the web application, or can be declared and coded in the groovity script itself.  You may also specify a closure instead of a class name as a passwordChecker, that takes username and password as arguments and returns a boolean.

Once you are integrating with other authentication services, you may find you want to restrict access to a subset of the accounts supported.  Groovity provides declarative access control; the simplest form is to hard-code an access control list of the usernames or keyIds allowed to access the script.

```
static web = [
  path: '/somePath',
  output: 'text/html',
  auth: [
    type:"basic",
    realm:"My Protected Service Name ...",
    passwordChecker:"MyPasswordChecker",
    acl:['abc','def']
  ]
]
class MyPasswordChecker implements com.disney.http.auth.server.basic.PasswordChecker{
            public boolean check(String username, String password){
                        return username.equals(password);
            }
}
<~Hello ${request.remoteUser}!~>
```

You may want to integrate with a separate service or custom logic to perform access control decisions, and that can be accomplished by specifying a custom AccessController; much like PasswordCheckers, this can be any java class name in the web application, or implemented locally in the script.

```
import javax.servlet.http.HttpServletRequest;
import java.security.Principal;

static web = [
  path: '/somePath',
  output: 'text/html',
  auth: [
    type:"basic",
    realm:"My Protected Service Name ...",
    passwordChecker:"MyPasswordChecker",
    accessController:"MyAccessController"
  ]
]
class MyPasswordChecker implements com.disney.http.auth.server.basic.PasswordChecker{
            public boolean check(String username, String password){
                        return username.equals(password);
            }
}
class MyAccessController implements com.disney.http.auth.server.AccessController{
            public boolean allow(Principal principal, HttpServletRequest request){
                        return ['xyz','jkl'].contains(principal.getName());
            }
}
<~Hello ${request.remoteUser}!~>
```

### <a name="digest"></a>Digest Auth

Already in its second incarnation (RFC 2617) after weaknesses in the original were uncovered (RFC 2069, now obsolete), digest authentication uses hashes including a user’s password to avoid sending raw credentials over the wire.  Digest authentication can be implemented in such a way as to limit the lifespan of an authentication token or even prevent re-use altogether through the application of server-generated nonces.  It also offers better support for mixed authentication realms under a single domain.  It is widely supported by browsers, but is more complicated to implement than other forms of authentication and few implementations cover the complete specification, most settling for the “auth” quality of protection that does not guarantee message integrity.

Digest authentication is configured in a similar way to basic auth, but there are some additional options and a different extension point for integrating custom password databases.  In it simplest form, with hard-coded passwords, configuration is practically identical to basic auth, with only the auth type differing.

```
static web = [
  path: '/somePath',
  output: 'text/html',
  auth: [
    type:"digest",
    realm:"My Protected Service Name ...",
    passwords:[
                user1:"user1pass",
                user2:"user2pass"
    ]
  ]
]

<~Hello ${request.remoteUser}!~>
```

Additional options allow you to set a custom server secret to enhance security, to control how long a server-generate nonce is valid (which defines the maximum amount of time the client has to respond to an authentication challenge, as well as the time window in which a malicious third party could attempt to replay requests), and to inform clients what subset of URLs in the current server can share the same authentication credentials.

```
static web = [
  path: '/somePath',
  output: 'text/html',
  auth: [
    type:"digest",
    realm:"My Protected Service Name ...",
    nonceSecret:"Some preferably random and secret string",
    maxNonceAge:30000,
    domain:"/my/protected/area/",
    passwords:[
                user1:"user1pass",
                user2:"user2pass"
    ]
  ]
];

<~Hello ${request.remoteUser}!~>
```

In order to integrate with an external password database, a PasswordDigester API is provided; in order to operate properly with the digest auth protocol, a PasswordDigester needs to be able, given a username and realm, to produce a binary MD5 hash of the logical string “username:realm:password”.  In this way passwords themselves don’t have to be available to the application, just the hash.  You can either implement PasswordDigester in java or Groovy code and reference it by name, or pass in a closure that takes username and realm as arguments and returns a byte[] of the hash.

```
static web = [
  path: '/somePath',
  output: 'text/html',
  auth: [
    type:"digest",
    realm:"My Protected Service Name ...",
    passwordDigester:"MyPasswordDigester"
  ]
]

class MyPasswordDigester implements com.disney.http.auth.server.digest.PasswordDigester{
            public byte[] digest(String username, String realm) throws java.security.NoSuchAlgorithmException{
                        return java.security.MessageDigest.getInstance("MD5").digest("${username}:${realm}:${username}".bytes);
            }
}

<~Hello ${request.remoteUser}!~>
```

You can also add “acl” or “accessController” to the configuration with exactly the same syntax and effect as with basic or signature auth - see the Basic Authentication documentation for details.

### <a name="sig"></a>Signature Auth

Instead of relying on a username and password, Signature authentication relies on a “keyId” and a corresponding symmetric HMAC encryption key, or asymmetric public/private RSA encryption key pair.  Signature authentication can be minimally used to guarantee that a request was signed with a specific key at a specific time, and is generally used to also guarantee that the request host and URI were not modified in transit.  Arbitrary http headers can also be signed, for example to provide message integrity guarantees by signing a Content-MD5 or Digest header.  This new form of authentication is primarily used for API calls and is not inherently supported by current browsers, though a JavaScript implementation can be used for AJAX API calls.

Signature auth is designed to work with security keys, which are distinct from passwords in that they are usually randomly generated and not meant to be remembered.  So “keyId” takes the place of username in Signature auth, and “key” takes the place of password.  Keys are also distinct from passwords in that they are tied to specific algorithms; Groovity supports both RSA and HMAC style signing keys.  For RSA encryption the client is expected to hold the private key, and the server should have the corresponding public key.

The minimal implementation of signature auth, like basic or digest, would be to hard code some security keys in the auth declaration.

```
static web = [
  path: '/somePath',
  output: 'text/html',
  auth: [
    type:"signature",
    realm:"My Protected Service Name ...",
    keys:[
            key1:[
                algorithm:"hmac-sha256",
                key:"8X39u5DsvVJ6nnP6jBI7to4ftrtko9qL"
            ],
            key2:[
                algorithm:"rsa-sha256",
                key: "MIIBvTCCASYCCQD55fNzc0WF7TANBgkqhkiG9w0BAQUFADAjMQswCQYDVQQGEwJKUDEUMBIGA1UEChMLMDAtVEVTVC1SU0EwHhcNMTAwNTI4MDIwODUxWhcNMjAwNTI1MDIwODUxWjAjMQswCQYDVQQGEwJKUDEUMBIGA1UEChMLMDAtVEVTVC1SU0EwgZ8wDQYJKoZIhvcNAQEBBQADgY0AMIGJAoGBANGEYXtfgDRlWUSDn3haY4NVVQiKI9CzThoua9+DxJuiseyzmBBe7Roh1RPqdvmtOHmEPbJ+kXZYhbozzPRbFGHCJyBfCLzQfVos9/qUQ88u83b0SFA2MGmQWQAlRtLy66EkR4rDRwTj2DzR4EEXgEKpIvo8VBs/3+sHLF3ESgAhAgMBAAEwDQYJKoZIhvcNAQEFBQADgYEAEZ6mXFFq3AzfaqWHmCy1ARjlauYAa8ZmUFnLm0emg9dkVBJ63aEqARhtok6bDQDzSJxiLpCEF6G4b/Nv/M/MLyhP+OoOTmETMegAVQMq71choVJyOFE5BtQa6M/lCHEOya5QUfoRF2HF9EjRF44K3OK+u3ivTSj3zwjtpudY5Xo="
            ]
      ]
    ]
];

<~Hello ${request.remoteUser}!~>
```

To externalize the database of keys, Groovity supports use of java keystore files, which can be located inside the web application, in an external file, or hosted at an HTTP url.  Along with the location of the keystore, you should also specify the type of keystore, the password used to encrypt the keystore and the entries within it, and a TTL that indicates how frequently the keystore should be reloaded.

In practice you may not want to keep even the location and password of keystores in the code; you can use the configuration framework to pass in that sensitive information using system properties.


```
static conf = [
  KEYSTORE_LOCATION : '...',
  KEYSTORE_PASSWORD : '...'
]
static web = [
  path: '/somePath',
  output: 'text/html',
  auth: [
    type:"signature",
    realm:"My Protected Service Name ...",
    keystore: [
                location: {conf.KEYSTORE_LOCATION},
                type:"JCEKS",
                password: {conf.KEYSTORE_PASSWORD},
                ttl:60000
    ]  
  ]
];

<~Hello ${request.remoteUser}!~>
```

There is also a KeyChain API that allows you to plug in arbitrary key retrieval
logic, for example to retrieve API keys from an application database.  You can wire this
in using a java or groovity className, or a closure that takes a keyId and returns
a Key object.

```
static web = [
  auth: [
			type:'signature',
			realm:"My Protected Service Name ...",
			keychain:{ keyId ->
				def users = load('/lib/users');
				def user = users.getUserByName(keyId);
				user?.signingKey
			}
	]
]
```


There are some additional options available to configure signature authorization, including the acl and accesscontroller configuration described in the Basic Authentication section.  Two other properties can be configured; maxDateDrift controls how much clock discrepancy is allowed between client and server (and therefore the time window in which requests could be replayed), and “headers” defines the set of headers that a client must sign in order to authenticate; per the spec by default only the Date header must be signed, but typically you would also want to sign the path, query string, and hostname, as follows.

```
static conf = [
  KEYSTORE_LOCATION : '...',
  KEYSTORE_PASSWORD : '...'
]
static web = [
  path: '/somePath',
  output: 'text/html',
  auth: [
    type:"signature",
    realm:"My Protected Service Name ...",
    maxDateDrift:5000,
    headers:["(request-target)","date", "host"],
    keystore: [
                location: {conf.KEYSTORE_LOCATION},
                type:"JCEKS",
                password: {conf.KEYSTORE_PASSWORD},
                ttl:60000
    ]  
  ]
];

<~Hello ${request.remoteUser}!~>
```

You can also add additional headers to the list to enhance security, e.g. force clients to provide and sign a Digest or Content-MD5 header to validate the request body.  The implementation will also correctly validate any additional headers the client chooses to sign beyond those required.

### <a name="mix"></a>Mixed Auth

If you support a diverse population of clients with different capabilities, you may want to support more than one authorization mechanism on an endpoint.  This is as simple as configuring a list of static 'web.auths'.  The framework will apply them in the order defined to incoming requests, and the first auth that successfully authenticates a user will be used for the response, regardless of whether the user is deemed authorized.  Be aware that failed authentication results in WWW-Authenticate response challenges; when you mix auth modes the response would then include a list of challenges, which is legal by spec but poorly supported by common user agents.  If you intend to offer mixed auth it is recommended that your clients pre-emptively authenticate rather than relying on challenge negotiation.


```
static web = [
  path: '/somePath',
  output: 'text/html',
  auths: [
    [
      type:"basic",
      realm: "My Basic Users",
      passwords: [
        basicUser:"basicPassword"
      ]    
    ],
    [
      type:"signature",
      realm:"My API Users",
      keys: [
        apiUser:[
          algorithm:"hmac-sha256",
          key:"apiSecret"
        ]
      ]         
    ]
  ]
];

<~Hello ${request.remoteUser}!~>
```

### <a name="verifier"></a>Custom Verifier

There may be cases where you want to integrate with an authentication system
that does not natively leverage HTTP auth protocols; for those cases Groovity
allows you to wire in a custom auth verifier to perform arbitrary logic to determine
whether a given request is authenticated and authorized.  Instead of providing a
configuration map for your auth declration, you would provide either a String className
of an implementation of **com.disney.http.auth.server.Verifier**, or a
closure that takes a ServerAuthorizationRequest and returns a map with boolean values for
"authenticated" and "authorized", and optionally a java.security.Principal to attach to the request.

Example:

```
static web=[
	path:'/testAuth',
	output:'text/html',
	auth:{
		request ->
			def rval = [ authenticated: false, authorized: false]
			def sessionUser = request.session.getAttribute('user')
			if(sessionUser){
				rval.authenticated = true;
				rval.authorized = true;
				rval.principal = [ getName: { sessionUser } ] as java.security.Principal
			}
			rval
	}
]

<~  Hello ${request.remoteUser} ~>
```


### <a name="policy"></a>Auth Policy

Groovity also allows you to declare a “policy” auth, which is used to share common authorization policies across multiple scripts.  A policy can either be just a pointer to an other groovy script with a static auth declaration that you want to re-use, or it can point to an authorization XML file in the web application, local filesystem or HTTP URL.  Policy auth can be declared with an additional ACL or AccessController to limit access to a subset of users allowed by the policy.

Example: re-use auth declaration of another script, but restrict the allowed user keyIds

```
static web = [
  path: '/somePath',
  output: 'text/html',
  auth: [
    policy:"/lib/authPolicy",
    acl:[
      "tom","leslie","andy"
    ]
  ]
];

<~Hello ${request.remoteUser}!~>
```

Example: load auth rules from XML file in WEB-INF

```
static web = [
  path: '/somePath',
  output: 'text/html',
  auth: [
    policy:"/WEB-INF/auth.xml",
  ]
];

<~Hello ${request.remoteUser}!~>
```

#### Policy XML Files

A policy XML file allows you to completely externalize authorization configuration from the application.  It’s structure is very similar to the configuration in groovy, except using XML tags.

Examples:
Digest authentication with inline credentials:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE auth SYSTEM "auth.dtd">
<auth>
  <digest>
    <realm>
      Application Users
    </realm>
    <passwords>
      <keyId>tom</keyId>
      <password>haverford</password>
      <keyId>ron</keyId>
      <password>swanson</password>
      <keyId>leslie</keyId>
      <password>knope</password>
      <keyId>andy</keyId>
      <password>dwyer</password>
    </passwords>
  </digest>
</auth>
```

Mixed basic and signature auth:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE auth SYSTEM "auth.dtd">
<auth>
  <basic>
    <realm>
      Basic Users
    </realm>
    <passwords>
      <keyId>basicUser</keyId>
      <password>basicpassword</password>
    </passwords>
  </basic>
  <signature>
    <realm>API Users</realm>
    <keys>
      <keyId>apiUser123</keyId>
      <key algorithm="hmac-sha256">someBase64Secret</key>
    </keys>
    <keystore>
      <location>http://my.secure.server/myapp/keystore.jceks</location>
      <password>myKeystorePassword</password>
      <type>JCEKS</type>
      <ttl>60000</ttl>
    </keystore>
    <headers>(request-target) host date</headers>
  </signature>
</auth>
```

## <a name="configuration"></a>Configuration

There are a number of  properties that Groovity Servlet supports to configure its behavior.
Most of these can be applied as servlet init-params, or via System properties in the environment prefixed with "groovity."  You may also specify the location of a properties file in the filesystem,
in the classpath or in the web application directory, using the system property or servlet init-param "groovity.propsFile".  This properties file if specified is also referenced as a possible source of all other groovity servlet configuration properties, and may also contain application-specific properties which are applied as a configurator to installed groovity scripts.  If you do not specify "groovity.propsFile", Groovity Servlet will check in the default location of "/groovity.properties" on the application classpath for application properties.

**asyncThreads**

The number of async worker threads to make available for background HTTP calls, default is 128

**caseSensitive**

Whether script and web paths should be treated as case sensitive, defaults to true

**defaultBinding**

A blob of JSON data that can be applied to all script bindings automatically

**errorPage**

If you include the groovity-error-page module, routes error page to a custom web path

**errorPageTag**

If you include the groovity-error-page module, skins the default HTML error page using a custom tag defined in your application

**ignoreStatusCodes**

A list of numeric HTTP status codes to prevent from logging, e.g. "400 401 403 404 405"

**jarDirectory**

Specify a directory for storing the output jars from runtime script compilation, and for loading at startup

**jarPhases**

specify which phases to apply to JARs ('STARTUP' for loading and/or 'RUNTIME' for writing)

**maxConnPerRoute**

maximum number of HTTP client connections per route

**maxConnTotal**

maximum number of total HTTP client connections

**propsFile**

location of a File (in classpath, webapp, or filesystem) containing servlet and/or application configuration properties

**scriptBaseClass**

Specify a subclass of groovy.lang.Script to act as base class for all groovity scripts

**sourceLocation**

A file or HTTP url pointing to a directory containing groovity source files
(for convenience, use sourceLocator for extensibility)

**sourcePhases**

specify which phases to automate script compilation ('STARTUP' and/or 'RUNTIME')

**sourcePollSeconds**

Scheduled interval for polling for script updates if sourcePhases includes 'RUNTIME'


## <a name="extensions"></a>Java Extensions

Groovity Servlet supports 7 different Java plugin APIs for you to fully customize
the runtime for your application or environment.  You can wire in your custom
implementations by specifying the className via init-params in the application
web.xml, or via System properties in the environment prefixed with "groovity."

**bindingDecorator**
*implements com.disney.groovity.BindingDecorator*

Use a BindingDecorator to add custom objects to the binding for all your scripts,
for example java service beans

**configurator**
*implements com.disney.groovity.conf.Configurator*

Use a Configurator to pull application configuration from a custom source, such as a database

**errorHandlerChainDecorator**
*implements com.disney.groovity.servlet.error.GroovityErrorHandlerChainDecorator*

Use an ErroHandlerChainDecorator to adjust or extend default groovity servlet error handling logic

**hostnameVerifier**
*implements javax.net.ssl.HostnameVerifier*

Specify a HostnameVerifier implementation to apply to the groovity HTTP client;
can be used for example to bypass SSL hostname verification

**shutdownHandler**
*implements java.lang.Runnable*

Specify a Runnable implementation to execute when the groovity servlet is destroyed,
e.g. to clean up resources or connections.

**sourceLocator**
*implements com.disney.groovity.source.GroovitySourceLocator*

Use a GroovitySourceLocator to access application scripts from a custom persistence
layer such as Amazon S3 or a custom database.

**trustStrategy**
*implements org.apache.http.ssl.TrustStrategy*

Configure a custom TrustStrategy for http client calls - for example to accept self-signed
certificates from remote hosts, set "groovity.trustStrategy=org.apache.http.conn.ssl.TrustSelfSignedStrategy"
