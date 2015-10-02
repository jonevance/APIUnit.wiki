| Field | Main Object  | Suite  | Test  | Description |
| ----- | :-----------: | :-----: | :----: | ----------- |
| [baseuri](#base-uri) | X | X | | The base URI for all contained tests |
| [username](#username-and-password) | X | X | X | Basic authentication |
| [name](#name) |  | X | X | Name of a test or suite |
| uri |  | | X | The URI to load |
| method | | | X | The [HTTP method](http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html) to use |
| data |  | | X | Data to be POSTed or PUT |
| query |  | | X | Data to be appended to URI as a query string |
| [headers](Tests#response-headers) | X | X | X | Validation tests to apply to the response headers |
| [output](Tests#output-main-body) | X | X | X | Validation tests to apply to the main response body |
| [requestheaders](#request-headers) | X | X | X | Custom HTTP headers to send |


##### Base URI

If the "baseuri" is in the main block or a suite, all tests underneath it (i.e. in the entire file if in the 
main block or in the entire suite if in the suite block) can use relative URIs like this:

```json
{
  "baseuri": "http://apiunit.popelli.com/",
  "test":
  {
    "method": "get",
    "uri": "Customers"
  }
}
```

##### Username and Password

If the main block, suite or test contains a "username" and "password" field, then basic header-based
authentication will be used:

```json
{
  "username": "admin",
  "password": "asd3acs0954n",
  "test":
  {
    "method": "get",
    "uri": "http://apiunit.popelli.com/Customers"
  }
}
```

The above will result in an HTTP request like this:

    GET / HTTP/1.1
    Authorization: Basic YWRtaW46YXNkM2FjczA5NTRu
    Host: apiunit.popelli.com


##### Name

A suite or test can have an explicit name.  This name will be used for filenames and script names, and therefore must be unique.
If you do not specify a name for a suite or a test, APIUnit will attempt to generate one based on other factors, but if this
is impossible, you will receive the error "Test name is not unique."  You should then specify a name for the offending test.


##### Request Headers 

In addition to the standard headers that will be sent and the [authentication](#username-and-password) that can be
simplified, you may send custom headers along with the request.  For example, to test caching support, you may send
the "If-Modified-Since" header like so:

```json
{
  "test":
  {
    "requestheaders":
    {
      "If-Modified-Since": "2015-10-02 20:00:00"
    },
    "method": "get",
    "uri": "http://apiunit.popelli.com/helloworld.html"
  }
}
```
