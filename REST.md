```javascript
options = {
  rest: {
    url: '/myapp/controller/action/',
    data: {
    }
  }
};
```

# HTTP methods
method    | id |   untable action
----------|----|-------------
PUT       |    | 
POST      |
GET       | *
GET       |

# Addons data to the request
See a `rest.data` property object. Is a custom object for you choice
For example for `CakePHP3` add contain models
```javascript
{
  rest: {
    url: /**/,
    data: {
      contain: ['ModelA', 'ModelB', /* ... */],
      conditions: [],
      fields: ['id', 'name'],
    }
  }
}
```