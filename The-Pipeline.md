Gidget emits several events, which you can register handlers for. Each event supports multiple handlers, which are executed in the order in which they were registered. The error and payload are passed through the pipeline, so there is opportunity to manipulate the outcome of an operation (i.e. a before.routeResolution handler might manipulate the route).

### tl;dr

#### Handlers
- pipeline.before.routeResolution(err, request, next)
- pipeline.before.routeExecution(err, request, next)
- pipeline.after.routeResolution(err, request, next)
- pipeline.after.routeExecution(err, request)
- pipeline.on.error(err)

#### Params
- @param **err** (Error): an exception if one was passed from earlier in the pipeline
- @param **request** (Object): the request object, in it's current state
- @param **uri** (Object): a URI object, which breaks a URL into it's parts (i.e. path, query, host, port, etc.)
- @param **next** (Function)(optional): When next is declared in your routeHandler, it must be executed to continue the pipeline. This gives you the opportunity to run asynchronous operations in your handler.

> note that the examples in this article comment out the ``composeLifecycle`` function of a ``Bootstrapper``. This is to illustrate that the recommended way to register events is in the ``composeLifecycle`` function.

### Registering a before-route-resolution event
Before a route is resolved, the before-route-resolution event is triggered.

```JavaScript
// Gidget.Bootstrapper({
//    composeLifecycle: function (err, gidgetApp, pipeline) {

        pipeline.before.routeResolution(function (err, req) {
            console.log('before route resolution', req);
        });

//    }
// });
```

### Registering a after-route-resolution event
After a route is resolved, the after-route-resolution event is triggered.

```JavaScript
// Gidget.Bootstrapper({
//    composeLifecycle: function (err, gidgetApp, pipeline) {

        pipeline.after.routeResolution(function (err, req) {
            console.log('after route resolution', req);
        });

//    }
// });
```

### Registering a before-route-execution event
Before a route is executed, the before-route-execution event is triggered.

```JavaScript
// Gidget.Bootstrapper({
//    composeLifecycle: function (err, gidgetApp, pipeline) {

        pipeline.before.routeExecution(function (err, req) {
            console.log('before route execution', req);
        });

//    }
// });
```

### Registering a after-route-execution event
After a route is executed, the after-route-execution event is triggered.

```JavaScript
// Gidget.Bootstrapper({
//    composeLifecycle: function (err, gidgetApp, pipeline) {

        pipeline.after.routeExecution(function (err, req) {
            console.log('after route execution', req);
        });

//    }
// });
```

### Registering an on-error event
When an error is emitted, it will be passed to all registered on-error handlers. The err argument of this may be manipulated from its original form: Gidget attempts to transform errors into JavaScript Error objects.

For instance, if the error, ``{ status: 500, message: 'whoops!' }``, is passed through the pipeline and Gidget emits that error, ``err.message`` would equal 'whoops!' and ``err.data`` would equal ``{ status: 500, message: 'whoops!' }``.


```JavaScript
// Gidget.Bootstrapper({
//    composeLifecycle: function (err, gidgetApp, pipeline) {

        pipeline.on.error(function (err) {
            throw err;
        });

//    }
// });
```


### The PipelineEvent
You can just register a function as an event handler, when registering pipeline events. When you need to register a more complex eventHandler, it's best to do this with a ``PipelineEvent``. PipelineEvents accept one argument with the following acceptable properties:

- **eventHandler** (Function): The action to be taken when the event is triggered (examples above).
- **once** (Boolean): when true, this event will be removed after the first time it is triggered.  
- **remove** (Function): When this function returns true, the eventHandler will be removed from the pipeline, and will not be triggered again. It accepts the same arguments as the eventHandler, omitting ``next``

> note that ``once`` and ``remove`` are not intended to be used together. ``once`` trumps ``remove``.

###Limiting an event to one execution

Sometimes we only want an eventHandler to be executed once. All event handlers that are registered in Hilary can be configured to behave this way by adding a ``once`` property to the eventHandler.

```JavaScript
// Gidget.Bootstrapper({
//    composeLifecycle: function (err, gidgetApp, pipeline) {

        pipeline.before.routeResolution(new gidgetApp.PipelineEvent({
            eventHandler: function (err, req) {
                console.log('before route resolution', req);
            },
            once: true
        }));
        
//    }
// });
```

### Removing events after they execute

Deciding whether or not an event can be removed is not always as simple as the ``once`` feature. To conditionally remove an event after it is triggered, use the ``remove`` feature. When ``remove`` returns true, the event will be removed from the pipeline and will not be triggered again.

```JavaScript
// Gidget.Bootstrapper({
//    composeLifecycle: function (err, gidgetApp, pipeline) {

        pipeline.before.routeResolution(new gidgetApp.PipelineEvent({
            eventHandler: function (err, req) {
                if (req.uri.path === '/foo') {
                    req.uri.path = '/foo/once';    
                }
            },
            // remove: when
            remove: function (err, req) {
                if (req.uri.path === '/foo/once') {
                    return true;
                }
            }
        }));
        
//    }
// });
```
