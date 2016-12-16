## Overview
The Server in the Aurelia Client Server Application is a Node JS program. While we looked a the server in some detail in the [Application Description](https://github.com/jet3723/au-client-server-skeleton/wiki/Application-Description), there is still more to discover. This tutorial will look into the server program itself in order to understand how the Node JS server program is assembled and what are the dependent packages used for in this program.

### Server Package Dependencies
The server program uses the following Node packages in the implementation of the server:
- **[express](https://www.npmjs.com/package/express) bills itself as a minimalist web framework with robust routing focusing on performance. The server uses **Express** for routing.
- **[NodeJS.Path](https://nodejs.org/docs/latest/api/path.html) used for file path name manipulation.
- **[serve-favicon](https://www.npmjs.com/package/serve-favicon) used for serving a **favicon**, the favorite/application icon shown within the web browser.
- **[morgan](https://www.npmjs.com/package/morgan) HTTP request logger middleware used to provide nice logging from the server.
- **[cookie-parser](https://www.npmjs.com/package/cookie-parser) is a parser looking for cookies in the HTTP that stream that bundles the cookies up into name/value pairs for use by other middleware within the server.
- **[body-parser](https://www.npmjs.com/package/body-parser) is a parser for the HTTP body. The body can be parsed into different forms including JSON.

The depth and breadth of available Open Source Node packages is [stunning](https://www.npmjs.com/browse/star).

### In-Depth Look at the Server Code
The server imports and/or instantiates all of the package dependencies using the **require** statement. 

      var express = require('express');
      var path = require('path');
      var favicon = require('serve-favicon');
      var logger = require('morgan');
      var cookieParser = require('cookie-parser');
      var bodyParser = require('body-parser');

      // Create a new instance of an express router
      var app = express(); 

Next the server creates the routes that the router will service. This is done by importing one of our own modules called **routers/index**. This module adds two routes to the router (**/** and **/api**), the default route an the web service API route.

      var router = require('./routes/index')(app);

Next a function is created that adds cross-domain requests to occur in the server. This function gets called when servicing an HTTP request. Note that this function modifies the HTTP response and then calls next() invoke the Node JS message handling flow. As I was researching this **next()** call I stumbled upon this site [HowToNode](https://howtonode.org) and it looks like something we should all check out.

      var allowCrossDomain = function(req, res, next) {
          res.header('Access-Control-Allow-Origin', '*');
          res.header('Access-Control-Allow-Methods', 'GET,PUT,POST,DELETE');
          res.header('Access-Control-Allow-Headers', 'Content-Type');
          
          next();
      };


Next you see all the middleware being configured. Things like:
- Setting up view paths 
- Configuring the **express** engine to use **ejs** for *html* files 
- Telling the server where the **favicon.ico** file is located
- Configuring the logger to **development** logging
- Adding the JSON parser and URL Encoder to the router.
- Adding the Cross Domain function to the router.
- Adding the Cookie Parser to the router.
- And finally adding the client path to the search path for static files (e.g. vendor-bundle.js, app-bundle.js).

          app.set('views', path.join(__dirname, 'views'));
          app.set('view engine', 'ejs');
          app.engine('html', require('ejs').renderFile);
          app.use(favicon('../client/favicon.ico'));
          app.use(logger('dev'));
          app.use(bodyParser.json());
          app.use(bodyParser.urlencoded({ extended: false }));
          app.use(allowCrossDomain);
          app.use(cookieParser());
          app.use(express.static(path.join(__dirname, '../client')));Now the server port is configured

Now the server port is configured.

      app.set('port', process.env.PORT || 9000);

And finally the server is started by listening to the port for requests.

      var server = app.listen(app.get('port'), function() {
          console.log('Express server listening on port ' + server.address().port);
      });

That is a basic Node JS server connected up and serving an Aurelia client. There will be further modifications to jazz up the server implementation later (@see [Adding Gulp](https://github.com/jet3723/au-client-server-skeleton/wiki/Adding-Gulp)). By jazz up I mean adding browser-sync behavior so that the server will reload the application when anything in the client source changes. That would be cool!

