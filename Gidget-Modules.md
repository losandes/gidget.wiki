Gidget Modules are akin to controllers. They are where you define your routes and route handlers. Every ``GidgetModule`` has ``get``, ``post``, ``put``, ``patch``, and ``del`` objects that can be defined with your routes. For more information about executing routes, read the [Default Route Engine article](https://github.com/Acatar/gidget/wiki/The-Default-Route-Engine).

### Registering routes, Nancy style
There are two ways that you can register your routes on a ``GidgetModule``. The first that we'll explore is inspired by [NancyFx](http://nancyfx.org/). We add the routes to an existing verb with brackets:

```JavaScript
var controller = new Gidget.GidgetModule();

contoller.get['/my/get'] = function (err, req) {
    console.log('/my/get', req);
};

contoller.post['/my/post'] = function (err, req) {
    console.log('/my/post', req);
    console.log('writable routes have a payload:', req.payload);
};

contoller.put['/my/put'] = function (err, req) {
    console.log('/my/put', req);
    console.log('writable routes have a payload:', req.payload);
};

contoller.patch['/my/patch'] = function (err, req) {
    console.log('/my/put', req);
    console.log('writable routes have a payload:', req.payload);
};

contoller.del['/my/del'] = function (err, req) {
    console.log('/my/del', req);
};
```

### Registering routes, express style
The second way you can register routes is inspired by [express](http://expressjs.com/).

```JavaScript
var controller = new Gidget.GidgetModule();

contoller.register.get('/my/get', function (err, req) {
    console.log('/my/get', req);
});

contoller.register.post('/my/post', function (err, req) {
    console.log('/my/post', req);
    console.log('writable routes have a payload:', req.payload);
});

contoller.register.put('/my/put', function (err, req) {
    console.log('/my/put', req);
    console.log('writable routes have a payload:', req.payload);
});

contoller.register.put('/my/patch', function (err, req) {
    console.log('/my/put', req);
    console.log('writable routes have a payload:', req.payload);
});

contoller.del('/my/del', function (err, req) {
    console.log('/my/del', req);
});
```

### The route pipeline
Each route can have a pipeline, which is to say that you can introduce ``before`` and ``after`` handlers. The easiest way to do this is to register the handler with a ``GidgetRoute``. The only required property on a ``GidgetRoute`` is the ``routeHandler``.

```JavaScript
var controller = new Gidget.GidgetModule();

contoller.get['/my/get'] = new GidgetRoute({
    before: function (err, req) {
        // do something before the routeHandler fires
        // changes you make to the request object are 
        // received by the routeHandler
    },
    routeHandler: function (err, req) {
        console.log('/my/get', req);
    },
    after: function (err, req) {
        // do something after the routeHandler fires    
    }
});
```

### Setting the page title
Each route can set the page title, from within the route handler by setting the `title` property on the `request`. After the route pipeline completes, `Gidget` updates the browser history, and will use the `request.title` if it is set. When it isn't set, `Gidget` will attempt to use the original `document.title` that existed with `Gidget` was loaded.

```JavaScript
var controller = new Gidget.GidgetModule();

controller.get['/examples/:example'] = function (err, req) {
    req.title = 'Examples | ' + req.params.example;
};
```