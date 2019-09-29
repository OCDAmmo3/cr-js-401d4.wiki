Express really isn't too difficult to use when it comes down to it. There's many ways to get information from websites and add more, change information, whatever you want to do. Setting it up is one thing. But each website needs the same things in some form.

    const express = require('express');
    const app = express();

    /*
    Anything else you may want to include to use express goes here, like app.use, app.get, app.post, app.put, etc.
    */

When it comes to connecting to the API, it gets a little more complicated, as you're going to cross files and will need some exports. Using module.exports you can export certain functions or classes, then const *name* = require('*filePathToClassOrFunction*');