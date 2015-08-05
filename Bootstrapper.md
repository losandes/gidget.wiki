The Gidget Bootstrapper provides a simple way to start your app. It is comprised of three handlers: ``composeLifecycle``, ``composeRoutes``, and ``onComposed``. It also accepts an argument for bootstrapping [Hilary](https://github.com/Acatar/hilaryjs): ``hilary``. In the following example, the properties are demonstrated in the order in which they will be executed.

```JavaScript
Gidget.Bootstrapper(null, {
    composeLifecycle: function (err, gidgetApp, pipeline) {
        // compose your lifecycle events here
        pipeline.on.error(function (err) {
            console.log(err);
        });
    },
    composeRoutes: function (err, gidgetApp) {
        // add your controllers
        // usually you would not define the controllers
        // here. you would merely register them
        var controller = new Gidget.GidgetModule();

        controller.get['/'] = function (err, res) {
            console.log('Home');
        };

        controller.get['/breweries/:brewery/beers/:beer'] = function (err, res) {
            console.log('Brewery', res.params.brewery);
            console.log('Beer', res.params.beer);
        };

        gidgetApp.registerModule(controller);
    },
    onComposed: function (err, gidgetApp) {
        // when
        if (!err) {
            console.log('Gidget is Ready!', gidgetApp);
        }
    }
});
```

If you are composing your application using Hilary, there are some additional features you can take advantage of. Note that in this example, we pass our Hilary scope into the Bootstrapper as the first argument. Again, the properties are demonstrated in the order in which they will be executed.

```JavaScript
Gidget.Bootstrapper(Hilary.scope('app'), {
    hilary: {
        composeLifecycle: function (err, scope, pipeline) {
            pipeline.registerEvent('hilary::before::register', function (scope, moduleInfo) {
                console.log('app::before::register', moduleInfo);
            });
        },
        composeModules: function (err, scope) {
            var singleton = 'hello world!';
            scope.register({ name: 'someSingleton', factory: function () { return singleton; } });
        },
        onComposed: function (err, scope) {
            console.log('Hilary is Ready!', gidgetApp);
            console.log(scope.resolve('someSingleton'));
        }
    },
    composeLifecycle: function (err, gidgetApp, pipeline) {
        // compose your lifecycle events here
        pipeline.on.error(function (err) {
            console.log(err);
        });
    },
    composeRoutes: function (err, gidgetApp) {
        // add your controllers
        // usually you would not define the controllers
        // here. you would merely register them
        var controller = new Gidget.GidgetModule();

        controller.get['/'] = function (err, res) {
            console.log('Home');
        };

        controller.get['/breweries/:brewery/beers/:beer'] = function (err, res) {
            console.log('Brewery', res.params.brewery);
            console.log('Beer', res.params.beer);
        };

        gidgetApp.registerModule(controller);
    },
    onComposed: function (err, gidgetApp) {
        // when
        if (!err) {
            console.log('Gidget is Ready!', gidgetApp);
        }
    }
});
```

### Asynchronous Bootstrapping
Each stage in the bootstrapper can accept a ``next`` argument to support asynchronous behaviors. [Asynchronous bootstrapping for hilary](https://github.com/Acatar/hilaryjs/wiki/Bootstrapper#asynchronous-bootstrapping) is supported, as well.

```JavaScript
Gidget.Bootstrapper(null, {
    composeLifecycle: function (err, gidgetApp, pipeline, next) {
        // compose your lifecycle events here
        $.get('/pipelines', function (asyncData) {
            pipeline.on.error(function (err) {
                console.log(err, asyncData.error);
            });

            next(err, gidgetApp);
        });
    },
    composeRoutes: function (err, gidgetApp) {
        $.get('/routes', function (asyncData) {
            // add your controllers
            // usually you would not define the controllers
            // here. you would merely register them
            var controller = new Gidget.GidgetModule();

            controller.get['/'] = function (err, res) {
                console.log('Home', asyncData);
            };

            controller.get['/breweries/:brewery/beers/:beer'] = function (err, res) {
                console.log('Brewery', res.params.brewery);
                console.log('Beer', res.params.beer);
            };

            gidgetApp.registerModule(controller);

            next(err, gidgetApp);
        });
    },
    onComposed: function (err, gidgetApp, start) {
        // when
        if (!err) {
            $.get('/composition', function (asyncData) {
                start();
                console.log('Gidget is Ready!', gidgetApp);
            });
        }
    }
});
```