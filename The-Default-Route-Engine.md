Gidget supports composable route engines, so you can roll your own pretty easily. The default route engine is a browser router, with support for browser history.

### Registering Modules
Routes are registered in the route engine when you register ``GidgetModules`` in the bootstrapper's ``composeRoutes`` function.

```JavaScript
// Gidget.Bootstrapper(scope, {

    composeRoutes: function (err, gidgetApp) {
        gidgetApp.registerModule(scope.resolve('homeController'));
    }

// });
```

When resolving routes, the route engine uses the first route that matches a given path. If you are not getting your expected route, the order in which it was registered may affect the outcome.

### Navigation
Gidget will intercept anchor clicks and the ``popstate`` of the browser, once it is loaded. When Gidget finds a match to the route, it will execute the rest of the pipeline. This behavior comes just by adding your modules (see above).

You can also navigate programmatically.

#### Navigate
`navigate` will attempt to execute a matching [GET] route, and update the browser history.

```JavaScript
gidgetApp.routeEngine.navigate({
    path: '/example2',
    data: { title: 'Example 2' },
    pushStateToHistory: true,
    callback: function (req) {
        console.log(req);
    }
});

// OR
gidgetApp.routeEngine.navigate('/example2', { title: 'Example 2' }, true);
```

#### Back
`back` will attempt to take you back to the previous route.

```JavaScript
gidgetApp.routeEngine.back();
```

You can also pass an optional index:

```JavaScript
gidgetApp.routeEngine.back(3);
```

#### Forward
`forward` will attempt to take you forward to a page you were at before going back.

```JavaScript
gidgetApp.routeEngine.forward();
```

You can also pass an optional index:

```JavaScript
gidgetApp.routeEngine.forward(3);
```

#### Go
`go` will attempt to take you a given state in the browser history.

```JavaScript
// backward
gidgetApp.routeEngine.go(-3);
// is the same as
gidgetApp.routeEngine.back(3);

// forward
gidgetApp.routeEngine.go(3);
// is the same as
gidgetApp.routeEngine.forward(3);
```

You can also pass an optional index:

```JavaScript
gidgetApp.routeEngine.forward(3);
```

#### Back To The Future
`backToTheFuture` will attempt to forward you to the last page that you were on, updating the history. For instance, lets say you navigated from page 1 to page 2. After calling `backToTheFuture`, you would again be on page 1. Unlike back, though, your history would show that you navigated from page 1, to page 2 and back to page 1 again.

```JavaScript
gidgetApp.routeEngine.backToTheFuture();
```

#### Get History
`getHistory` will provide you with the history array for moving backwards.

```JavaScript
gidgetApp.routeEngine.getHistory();
```

#### Get Last Route
`getLastRoute` just provides the previous route that was executed.

#### Get Future
`getFuture` will provide you with the history array for moving forwards.

```JavaScript
gidgetApp.routeEngine.getFuture();
```

##### Setting page titles

You can set the title of the page three different ways now. In this first example, inside your route handler, when you set the `title` on the `request`, the `routeEngine` will respect this title when setting the browser history.

```JavaScript
var controller = new Gidget.GidgetModule();

controller.get['/examples/:example'] = function (err, req) {
    req.title = 'Examples | ' + req.params.example;
};
```

When programmatically navigating to another page, you can set the title, by defining it in the second argument.
```JavaScript
gidgetApp.routeEngine.navigate('/example2', { title: 'Example 2' });
```

If you want to manipulate the title of the current page, without navigating to another page, you can use `updateHistory`.
```JavaScript
gidgetApp.routeEngine.updateHistory('/example2', { title: 'Example 2' });
```

#### Get
`get` will attempt to execute a matching [GET] route.

```JavaScript
gidgetApp.routeEngine.get('/example2', function (req) {
    console.log(req);
});
```

#### Post
`post` will attempt to execute a matching [POST] route.

```JavaScript
gidgetApp.routeEngine.post('/example2', { id: 42, name: 'hello' }, function (req, payload) {
    console.log(req, payload);
});
```

#### Put
`put` will attempt to execute a matching [PUT] route.

```JavaScript
gidgetApp.routeEngine.put('/example2', { id: 42, name: 'hello' }, function (req, payload) {
    console.log(req, payload);
});
```

#### Patch
`patch` will attempt to execute a matching [PATCH] route.

```JavaScript
gidgetApp.routeEngine.patch('/example2', { id: 42, name: 'hello' }, function (req, payload) {
    console.log(req, payload);
});
```

#### Delete
`del` will attempt to execute a matching [DELETE] route.

```JavaScript
gidgetApp.routeEngine.del('/example2', function (req) {
    console.log(req);
});
```
