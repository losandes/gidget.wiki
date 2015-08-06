Gidget emits several events, which you can register handlers for. Each event supports multiple handlers, which are executed in the order in which they were registered. The error and payload are passed through the pipeline, so there is opportunity to manipulate the outcome of an operation (i.e. a before.routeResolution handler might manipulate the route).

### tl;dr

#### Handlers
- pipeline.before.routeResolution(err, uri, next)
- pipeline.before.routeExecution(err, response, next)
- pipeline.after.routeResolution(err, response, next)
- pipeline.after.routeExecution(err, response, next)
- pipeline.on.error(err)

#### Params
- @param **err** (Error): an exception if one was passed from earlier in the pipeline
- @param **response** (Object): the response object, in it's current state
- @param **uri** (Object): a URI object, which breaks a URL into it's parts (i.e. path, query, host, port, etc.)
- @param **next** (Function)(optional): When next is declared in your routeHandler, it must be executed to continue the pipeline. This gives you the opportunity to run asynchronous operations in your handler.

> note that the examples in this article comment out the ``composeLifecycle`` function of a ``Bootstrapper``. This is to illustrate that the recommended way to register events is in the ``composeLifecycle`` function.

### Registering a before-route-resolution event
Before a route is resolved, the before-route-resolution event is triggered.

```JavaScript
// scope.Bootstrapper({
//    composeLifecycle: function (err, gidgetApp, pipeline) {

        pipeline.before.routeResolution(function (err, uri) {
            console.log('before route resolution', uri);
        });

//    }
// });
```

### Registering a after-route-resolution event
After a route is resolved, the after-route-resolution event is triggered.

```JavaScript
// scope.Bootstrapper({
//    composeLifecycle: function (err, gidgetApp, pipeline) {

        pipeline.after.routeResolution(function (err, res) {
            console.log('after route resolution', res);
        });

//    }
// });
```

### Registering a before-route-execution event
Before a route is executed, the before-route-execution event is triggered.

```JavaScript
// scope.Bootstrapper({
//    composeLifecycle: function (err, gidgetApp, pipeline) {

        pipeline.before.routeExecution(function (err, res) {
            console.log('before route execution', res);
        });

//    }
// });
```

### Registering a after-route-execution event
After a route is executed, the after-route-execution event is triggered.

```JavaScript
// scope.Bootstrapper({
//    composeLifecycle: function (err, gidgetApp, pipeline) {

        pipeline.after.routeExecution(function (err, res) {
            console.log('after route execution', res);
        });

//    }
// });
```

### Registering an on-error event
When an error is emitted, it will be passed to all registered on-error handlers.

```JavaScript
// scope.Bootstrapper({
//    composeLifecycle: function (err, gidgetApp, pipeline) {

        pipeline.on.error(function (err) {
            if (err && err.message) {
                throw err;
            } else if (typeof err === 'string') {
                throw new Error(err);
            } else {
                console.log(err);
            }
        });

//    }
// });
```