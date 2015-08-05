Gidget Modules are akin to controllers or Nancy Modules. They are where you define your routes and route handlers. Every ``GidgetModule`` has ``get``, ``post``, ``put``, and ``del`` objects that can be defined with your routes.

### Registering routes, Nancy style
There are two ways that you can register your routes on a ``GidgetModule``. The first that we'll explore is inspired by [NancyFx](http://nancyfx.org/). We add the routes to an existing verb with brackets:

```JavaScript
var controller = new Gidget.GidgetModule();

contoller.get['/my/get'] = function (err, res) {
    console.log('/my/get', res);
};

contoller.post['/my/post'] = function (err, res) {
    console.log('/my/post', res);
};

contoller.put['/my/put'] = function (err, res) {
    console.log('/my/put', res);
};

contoller.del['/my/del'] = function (err, res) {
    console.log('/my/del', res);
};
```

### Registering routes, express style
The second way you can register routes is inspired by [express](http://expressjs.com/).

```JavaScript
var controller = new Gidget.GidgetModule();

contoller.register.get('/my/get', function (err, res) {
    console.log('/my/get', res);
});

contoller.register.post('/my/post', function (err, res) {
    console.log('/my/post', res);
});

contoller.register.put('/my/put', function (err, res) {
    console.log('/my/put', res);
});

contoller.del('/my/del', function (err, res) {
    console.log('/my/del', res);
});
```

### The route pipeline
Each route can have a pipeline, which is to say that you can introduce ``before`` and ``after`` handlers. The easiest way to do this is to register the handler with a ``GidgetRoute``. The only required property on a ``GidgetRoute`` is the ``routeHandler``.

```JavaScript
var controller = new Gidget.GidgetModule();

contoller.register.get('/my/get', new GidgetRoute({
    before: function (err, res) {
        // do something before the routeHandler fires
        // changes you make to the response object are 
        // received by the routeHandler
    },
    routeHandler: function (err, res) {
        console.log('/my/get', res);
    },
    after: function (err, res) {
        // do something after the routeHandler fires    
    }
}));
```
