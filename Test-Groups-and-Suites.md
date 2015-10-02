#### Test Groups

To produce multiple tests in a single file, just make your "test" field an array of tests:

```json
{
  "test":
  [
    {
      "method": "get",
      "uri": "http://apiunit.popelli.com/helloworld.html",
      "output": "Hello, world"
    },
    {
      "method": "get",
      "name": "SecondGet",
      "uri": "http://apiunit.popelli.com/helloworld.html",
      "output": "Hello, world"
    }
  ]
}
```

### Suites

A test suite is a group of similar tests whose generated scripts will be stored in a single file.  A test definition
can have multiple suites:

```json
{
  "suite":
  [
    {
      "name": "Gets",
      
      "test":
      [
        {
          "method": "get",
          "uri": "http://apiunit.popelli.com/helloworld.html",
          "output": "Hello, world"
        },
        {
          "method": "get",
          "name": "SecondGet",
          "uri": "http://apiunit.popelli.com/helloworld.html",
          "output": "Hello, world"
        }
      ]
    },
    {
      "name": "Puts",
      
      "test":
      [
        {
          "method": "put",
          "uri": "http://apiunit.popelli.com/Customers/100",
          "data":
          {
            "Phone": "111-111-1111"
          }
        },
        {
          "method": "put",
          "name": "SecondPut",
          "uri": "http://apiunit.popelli.com/Customers/101",
          "data":
          {
            "Phone": "222-222-2222"
          }
        }
      ]
    }
  ]    
}
```
 