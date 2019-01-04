# Extensions

Extensions are meant to be a very simple way to add functionality without deeply embedding the code into the core components.
Extensions can be as simple or complex as you want, so long it has a single entry point.

## Loading Extensions
You can then load your extension from your server component like so:

In the server component: `this.loadExtension('my-extension', 'identifier');`
In any other component: `this.server.loadExtension('my-extension', 'identifier');`

and once loaded, can access the extension via the server.extensions object:

In the server component: `this.extensions['identifier'];`
In any other component: `this.server.extensions['identifier'];`

## Creating Extensions

I would personally recommend the following way, but its preference so you do you:
```
src/
    extensions/
        my-extension/
            index.js
            assets/
                ...
            libs/
                ...
            ...etc
```

The important part is the `index.js` file. This is a very basic example, but should give you an idea of the minimal requirements for an extension's entry point/file.

```javascript
class Example {
    // server will always be passed to an extension as the first property
    constructor(server) {
        this.server = server;
    }

    // An async load() method is required. This is where you can initialise/setup
    // anything you might need before the extension becomes useable.
    async load() {
        // eg setup tables in the database, create filder/directories, connect to servers etc.
    }
};

export default Example;
```

As you can see, the only requirement for an extion is:

* The entry file exports a class
* The class has an `async load()` method.

That is it! You have access to every part of the application via the `server` property
