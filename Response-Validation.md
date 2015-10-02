### Exact match
  
The response text must match your validation text byte-for-byte:
 
```json
"test":
{
  "uri": "http://apiunit.popelli.com/helloworld.html",
  "method": "get",
  "output": "Hello, world"
}
```

If the response body contains anything other than exactly "Hello, world" then the test will fail.
  
### Regular Expressions
  
The response text must match your validation [regular expression](http://www.regular-expressions.info/):
```json
"test":
{
  "uri": "http://apiunit.popelli.com/helloworld.html",
  "method": "get",
  "output": "/Hello.*/"
}
```

The following responses would all pass the test:
  
* Hello, world
* Hello buddy
* Hellokitty
  
And the following responses would fail:
  
* hello, world
* hi buddy
* abcdefghijklmnopqrstuvwxyz
    
Any parenthized portion of your expressions will be saved globally for use later within the [test group](Test-Groups-and-Suites) 
or [suite](Test-Groups-and-Suites#suites) in URIs, queries or data posts / puts using common $N notation.  For example:

```json
"test":
[
  {
    "uri": "http://apiunit.popelli.com/Customers",
    "method": "get",
    "output":
    {
      "Customers":
      [
        {
          "ID": "/([0-9])+/",
          "First": "<string(64)>",
          "Last": "<string(128)>"
        }
      ]
    }
  }, 
  {
    "uri": "http://apiunit.popelli.com/Customers/$1",
    "method": "delete"
  }, 
  {
    "uri": "http://apiunit.popelli.com/Customers/$2",
    "method": "put",
    "data":
    {
      "First": "Bob",
      "Last": "Smith"
    }
  } 
]
```
The first test retrieves a list of customers and validates the ID code, first and last name; however, note that the digits
of the ID code are within parentheses, so they are stored for later use.  The second test, therefore, is deleting the first
customer in the list and the second test is updating the second customer in the list.

    
### Field Type and Length
    
The response text must be an appropriate type and length:
```json
"test":
{
  "uri": "http://apiunit.popelli.com/helloworld.html",
  "method": "get",
  "output": "<string(10,20)>"
}
```
| Validator           | Meaning                                         | Pass                        | Fail                      |
| ------------------- | ----------------------------------------------- | --------------------------- | ------------------------- |
| &lt;number&gt;      | a number                                        | 1, 2, 1092.5                | a, Hello                  | 
| &lt;string&gt;      | a string                                        | Hello, 1, $#%               | {} (object), \[\] (array) | 
| &lt;char(N)&gt;     | exactly N characters                            | (assuming N of 2): ab, 11   | abc, x                    | 
| &lt;char&gt;        | same as &lt;char(1)&gt;                         | a, 2, B                     | ab, Hello                 | 
| &lt;string(N,M)&gt; | a string of at least N characters and at most M | (assuming 2,4): ab, 09, TBD | a, Hello                  | 
| &lt;string(M)&gt;   | same as &lt;string(0,M)&gt;                     | (assuming N of 2): ab, 11   | abc, x                    | 
| &lt;email&gt;       | a valid email address                           | mail@gmail.com              | gmail.com, Hello          | 

### Objects and Arrays

To indicate that a result field should be an object or an array, simply create is as the field you wish to test:
```json
"test":
{
  "uri": "http://apiunit.popelli.com/helloworld.html",
  "method": "get",
  "output": 
  {
    "Status": "SUCCESS",
    "Customers":
    [
      {
        "ID": "/[0-9]+/",
        "First": "<string(64)>",
        "Last": "<string(128)>"
      }
    ]
  }
}
```
    
In this example, the output must be a valid JSON object.  The object must contain a field called "Status" with the exact text
"SUCCESS."  It must also contain a field "Customers" that is itself an array of objects.  Array validators have a special case:
if only one object exists in an array validator, then the length of the response array will not be tested.  Rather, each
object in the response array will be tested against the single object in the validator array.  As this relates to the above 
example, regardless of how many customer objects are returned, each one must have an ID field (matching the regular expression
/\[0-9\]+/), a First field with a string no longer than 64 characters and a Last field no longer than 128 characters.
    
If a response object has additional fields not specified in the validator, the test will fail.  If the validator object has
fields not returned in the response, the test will fail.  If a validator array is NOT one single object, then the response
array must have the same number of objects as the validator.
    
    
    