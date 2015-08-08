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

[TODO: `navigate`, `get`, `post`, `put`, `del`]


### Setting page titles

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
