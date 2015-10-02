### Hello, World

```json
{
  "test":
  {
    "method": "get",
    "uri": "http://apiunit.popelli.com/helloworld.html",
    "output": "Hello, world"
  }
}
```

### List / Search

This example searches for customers named John, retrieves the resulting list, checks for a successful outcome (in 
the "Status" field) and assures that each customer object is valid (numeric ID code, valid date format in "Created"
and "Modified," single character "Status" code, "First" and "Last" names within size expectation and valid characters
in "Phone" and "Mobile").  In addition, it sends basic authentication.

```json
{
  "test":
  {
    "method": "get",
    "uri": "http://apiunit.popelli.com/Customers",
    "query":
    {
      "First": "John"
    },
    "username": "admin",
    "password": "asd3acs0954n"
    "output":
    {
      "Status": "SUCCESS", 
      "Customers":
      [  
        {  
          "ID": "/[0-9]+/",
          "Created": "/[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}:[0-9]{2}/",
          "Modified": "/[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}:[0-9]{2}/",
          "Status": "<char>",
          "Email": "<email>",
          "First": "<string(64)>",
          "Last": "<string(128)>",
          "Phone": "/[+0-9-_ ]{0,20}/",
          "Mobile": "/[+0-9-_ ]{0,20}/"
        }
      ],
    
  }
}
```  

### Multiple Suites

Here is a large example that defines two suites, one for customers and one for employees.  Each suite defines four 
tests:

1. Add a record, validate body
2. Modify the record just added, validate HTTP response code
3. Retrieve the record just added, validate body
4. Delete the record just added, validate HTTP response code

```json
{
  "baseuri": "http://apiunit.popelli.com/",
  "suite":
  [
    {
      "name": "Customers",
      "test":
      [
        {
          "uri": "Customers",
          "method": "post",
          "data":
          {
            "Email": "mail@gmail.com",
            "First": "Bob",
            "Last": "Smith"
          },
          "output":
          {
            "Customer":
            {
              "ID": "/([0-9])+/",
              "First": "Bob",
              "Last": "Smith"
            }
          }
        }, 
        {
          "uri": "Customers/$1",
          "method": "put",
          "data":
          {
            "First": "Bill",
            "Last": "Jones"
          },
          "headers":
          {
            "HTTPStatusCode": 200
          }
        }, 
        {
          "uri": "Customers/$1",
          "method": "get",
          "output":
          {
            "Customer":
            {
              "ID": "/([0-9])+/",
              "First": "Bill",
              "Last": "Jones"
            }
          }
        }, 
        {
          "uri": "Customers/$1",
          "method": "delete",
          "headers":
          {
            "HTTPStatusCode": 200
          }
        }
      ]
    },
    {
      "name": "Employees",
      "test":
      [
        {
          "uri": "Employees",
          "method": "post",
          "data":
          {
            "Email": "mail@gmail.com",
            "First": "Bob",
            "Last": "Smith"
          },
          "output":
          {
            "Employee":
            {
              "ID": "/([0-9])+/",
              "First": "Bob",
              "Last": "Smith",
              "SSN": "/[0-9]{3}-[0-9]{2}-[0-9]{4}/"
            }
          }
        }, 
        {
          "uri": "Employees/$1",
          "method": "put",
          "data":
          {
            "First": "Bill",
            "Last": "Jones"
          },
          "headers":
          {
            "HTTPStatusCode": 200
          }
        }, 
        {
          "uri": "Employees/$1",
          "method": "get",
          "output":
          {
            "Employee":
            {
              "ID": "/([0-9])+/",
              "First": "Bill",
              "Last": "Jones",
              "SSN": "/[0-9]{3}-[0-9]{2}-[0-9]{4}/"
            }
          }
        }, 
        {
          "uri": "Employees/$1",
          "method": "delete",
          "headers":
          {
            "HTTPStatusCode": 200
          }
        }
      ]
    }
  ]
}
```
