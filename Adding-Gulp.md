This tutorial describes how to improve the application development process using [Gulp](https://www.npmjs.com/package/gulp).

## What Is Gulp and Why Should I Use It
Gulp a Node package used to automate and streamline the development process. Think of Gulp as the web developer's **make**, a tool commonly used in **C/C++** development. 

The application that has been built so far (**master** branch of the [au-client-server-skeleton](https://github.com/jet3723/au-client-server-skeleton/)) takes quite a few steps to get client changes displayed on the web browser. The steps generally look follow this pattern:
- Make a change to a client source file
- Execute the Aurelia build process to compile the source and repackage the app and vendor bundles.
- Restart the server.

While this may not seem overwhelming, think about how many times you may change client source files during the course of developing a complex client. Hundreds or more? What if after changing a client source file the build process was AUTOMATICALLY kicked off and the browser was reloaded with the latest changes? Does this sound too good to be true? It isn't and this is one way in which Gulp becomes quite useful. This is what I wanted for my project and this tutorial is one way to go about it.

### Gulp Applied to [au-client-server-skeleton](https://github.com/jet3723/au-client-server-skeleton/))
Before starting to apply Gulp to this project I knew just that Gulp existed and I'd seen it used in other projects. I started by reading the [Gulp Documentation](https://github.com/gulpjs/gulp/blob/master/docs/README.md). Gulp is configured using a javascript file called **gulp.js** and it usually goes in your client or server directory. In my implementation I wanted the following behaviors in my server:
- Be able to start my server with one command **gulp**
- Be able compile and bundle my client using the command **gulp bundle**
- Be able to reload my web browser with newly compiled client code AUTOMATICALLY.
- Be able to log the HTTP requests that were occurring with the server.

### Process of Adding Gulp to [au-client-server-skeleton](https://github.com/jet3723/au-client-server-skeleton/))
I started with an empty **gulp.js** file. The reason I started this way is that I wanted to understand everything that was going into the gulp program and why it was going in. Now I admit, I looked at other gulp programs and decided whether to copy the functionality that I saw or not.



 