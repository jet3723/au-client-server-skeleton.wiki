This tutorial describes how to improve the application development process using [Gulp](https://www.npmjs.com/package/gulp).

## What Is Gulp and Why Should I Use It
Gulp is a Node package used to automate and streamline the development process. Think of Gulp as the web developer's **make**, a tool commonly used in **C/C++** development. 

The application that has been built so far (**master** branch of the [au-client-server-skeleton](https://github.com/jet3723/au-client-server-skeleton/)) takes quite a few steps to get client changes displayed on the web browser. The steps generally look follow this pattern:
- Make a change to a client source file
- Execute the Aurelia build process to compile the source and repackage the app and vendor bundles.
- Restart the server.

While this may not seem overwhelming, think about how many times you may change client source files during the course of developing a complex client. Hundreds or more? What if after changing a client source file the build process was AUTOMATICALLY kicked off and the browser was reloaded with the latest changes? Does this sound too good to be true? It isn't and this is one way in which Gulp becomes quite useful. This is what I wanted for my project and this tutorial is one way to go about it.

### Gulp Applied to [au-client-server-skeleton](https://github.com/jet3723/au-client-server-skeleton/)
Before starting to apply Gulp to this project I knew just that Gulp existed and I'd seen it used in other projects. I started by reading the [Gulp Documentation](https://github.com/gulpjs/gulp/blob/master/docs/README.md). Gulp is configured using a javascript file called **gulp.js** and it usually goes in your client or server directory. In my implementation I wanted the following behaviors in my server:
- Be able to start my server with one command **gulp**
- Be able compile and bundle my client using the command **gulp bundle**
- Be able to reload my web browser with newly compiled client code AUTOMATICALLY.


### Process of Adding Gulp to [au-client-server-skeleton](https://github.com/jet3723/au-client-server-skeleton/)
I started with an empty **gulpfile.js** file. The reason I started this way is that I wanted to understand everything that was going into the gulp program and why it was going in. Now I admit, I looked at other gulp programs and decided whether to copy the functionality that I saw or not. 

I read enough to know that the node modules **browser-sync** and **nodemon** were the tools that were used to accomplish file watching and browser reloading. I wasn't quite sure how to apply them but I found this [code](https://gist.github.com/sogko/b53d33d4f3b40d3b4b2e) that shows how to make the magic happen. Thanks to [Hafiz Ismail](https://gist.github.com/sogko) for sharing this code.

This was close to what I needed with the exception that the only files being monitored were those that were in the server. And while I want any changes within the server to cause the browser to reload, many of my files aren't in the server but in the client. This seemed like a simple change -- change one line and the server should be monitoring files in the server and client. Here is the one line change:

Hafiz's code:

      gulp.task('browser-sync', ['nodemon'], function() {
	  browserSync.init(null, {
              proxy: "http://localhost:5000",
              files: ["public/**/*.*"],
              browser: "google chrome",
              port: 7000,
	  });
      }); 

My code:

      gulp.task('browser-sync', ['nodemon'], function() {
          browserSync.init(null, {
              proxy: "http://localhost:9000",
              files: ["**/*.*", "../client/scripts/app-bundle.js", "../client/scripts/vendor-bundle.js"],
              browser: "safari",
              port: 7000,
          });
      });

 
Generally speaking the significant change was applied to the **files** property. Remember from the previous tutorial [Application Description](https://github.com/jet3723/au-client-server-skeleton/wiki/Application-Description) in the **Building the Client Application**, it was explained that the output files from the client build process were the application and vendor bundles. So, it made sense to monitor those files and reload the browser content when those files changed.

That is fine but only accomplishes reloading when the client is rebuilt or when files on the server change. I have the goal of changing files on the client which triggers a rebuild of the client. I'm not done yet...

Looking further into Gulp I discovered a package called [gulp-watch](https://www.npmjs.com/package/gulp-watch). This package is a file watcher. When files change a callback function is called. This leaves a lot of room to supply just about any functionality I want. What do I want?

When a client file changes I want to rebuild the client. My server is already watching the client bundles to see when they change. So lets see how **gulp-watch** will be used.

First I have to include the **gulp-watch** package in my program.

      var watch = require('gulp-watch');

Then I added a watch for my client files. I wanted to have the watcher call a function when any of my client source files changed. The callback function is called **bundletask**. This is how the watcher was included:

      gulp.task('browser-sync', ['nodemon'], function() {
          browserSync.init(null, {
              proxy: "http://localhost:9000",
              files: ["**/*.*", "../client/scripts/app-bundle.js", "../client/scripts/vendor-bundle.js"],
              browser: "safari",
              port: 7000,
	    });
         watch('../client/src/*.*', { events: ['change']}, bundletask);
      });

Simple as adding one line code. Of course as I always stress, it has to be the RIGHT line of code. The watcher will generate a few kinds of events depending on how the files were changed. I was only interested in when the source files changed.

Now on to the **bundle** task function. I want to rebuild the client when **bundletask** is called. As was mentioned in the [Application Description](https://github.com/jet3723/au-client-server-skeleton/wiki/Application-Description) tutorial, building the client is as simply as running the command **au build**. So that is all I should need to do --- well not quite. 

Here is the plan: 
- Change directory into the client directory.
- Execute the build. 
- Capture any build error and print it on the log.
- Go back to the server directory.

Here is the code:

      function bundletask(v) {
        console.log("Running 'Client Bundle' commands");
        
        // Ignore environment.js as it gets "changed" during a build.
        // In reality the access time gets modified and that counts as a change
        if ((typeof(v) != 'undefined'))
        {
          if (v.relative == "environment.js")
          {
            // skip this guy
            return;
           }
         }
         
         // save the server directory
         var cwd = process.cwd();
         
         // change to the client directory
         process.chdir('../client');
         
         // execute the au build
         const bundle = spawn('au', ['build','--env','dev']);
         
         // catch any errors reported on the output
         // and print them to the server log
         bundle.stdout.on('data', (data) => {
           if (data.includes("Error") == true) {
             console.error(colors.red(data.toString('utf8')), 1);
           }
         });
         
         // go back to the server directory
         process.chdir(cwd);
       }

Reading down through this code you might spot something in the very beginning that you didn't expect to see. In fact a few things you might not have expected to see. The first is the function parameter **v**. What is **v**? Well, according to the **gulp-watch** documentation when the callback is called there is a parameter of type **Vinyl** from the Node package Vinyl. This object gives details about the changed file. The attribute **v.relative** is the name of the file that changed. This all seems like a reasonable parameter to have for this function.

The next thing you notice is that there is a specific file being skipped in the **bundletask** function. The file **environment.js** resides in the directory **/client/src** directory. This file gets read every time the client code is built. No one is changing the file and the build isn't changing the file. However, the access time of the file is changing and this is causing the file to appear changed to the **gulp-watch** package. This was not expected when first coding the **bundletask** function. Can you think of any nasty side-effect that could occur if I were to rebuild when this **environment.js** file changed? That is right! A continuous and never ending build cycle!!!! So always be learning and learn to adapt are good attributes for programmers to take on. In this case I chose to simply ignore any changes being reported for this file.

After this chunk of code you see the plan being executed. All fairly straight-forward except for the catching of build errors. Here I had to capture the standard output from the build process and then look to see if any errors were reported. When they were reported I copied the error information to the console and made sure to colorize the  text to red.

## Summary
There you have it. Now when client files are changed the browser is reloaded with a freshly minted set of bundles and the developer simply edits files and tests the results. Gulp is incredibly powerful and I'm sure I've just scratched the surface with how it can be used. But hopefully this tutorial provides some useful insight into Gulp and why you may want to use it.

One thing to note is that the browser's URI is now http://localhost:7000.

* Side Note: There may be other more elegant ways of accomplishing these goals. I'm still learning. If you know of a better way to accomplish this behavior I would appreciate it if you contacted me and shared your wisdom. *